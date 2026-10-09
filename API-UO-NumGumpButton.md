# UO.NumGumpButton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Активирует существующую кнопку серверного гампа по строгому индексу окна и точному ButtonID.

## Точный синтаксис

```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

## Параметры

- `GumpIndex` — Обязательный Integer — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.
- `Value` — Integer — ButtonID из описания обычной кнопки. Не номер строки, не graphic кнопки, не GumpID.

## Возвращает

Integer (Boolean) — 1, если окно и кнопка найдены и локальное действие выполнено; 0, если нет окна/кнопки. Смена страницы тоже возвращает 1. Это не подтверждение обработки сервером.

Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся состояние.

## Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Кнопка SwitchPage переключает страницу локально. Кнопка Activate вызывает ответ гампа; окно обычно закрывается. В отличие от SendGumpSelect, эта команда требует существующий ButtonID в дереве контролов.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Активирует существующую кнопку серверного гампа по строгому индексу окна и точному ButtonID.

Зарегистрированные формы:
```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.

Проверенный фрагмент C#:
```csharp
case "numgumpbutton": return (bridge is IApiGumpAccess buttons
                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ActivateGumpButton

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Кнопка SwitchPage переключает страницу локально. Кнопка Activate вызывает ответ гампа; окно обычно закрывается. В отличие от SendGumpSelect, эта команда требует существующий ButtonID в дереве контролов.

Проверенный фрагмент C#:
```csharp
public int ActivateGumpButton(int gumpId, int buttonId)
            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ActivateGumpButton`.

Integer (Boolean) — 1, если окно и кнопка найдены и локальное действие выполнено; 0, если нет окна/кнопки. Смена страницы тоже возвращает 1. Это не подтверждение обработки сервером.


## Примеры

### Нажать известную кнопку

```vb
# Нажать известную кнопку
#
# Активирует существующую кнопку серверного гампа по строгому индексу окна и точному ButtonID.
#
# Integer (Boolean) — 1, если окно и кнопка найдены и локальное действие выполнено; 0, если нет
# окна/кнопки. Смена страницы тоже возвращает 1. Это не подтверждение обработки сервером.

SUB Main()
    # 0 — индекс окна, 77 — пример ButtonID из инспектора. Для вашей формы нужен её реальный ID.

    VAR ok = UO.NumGumpButton(0, 77)
    IF ok = 0 THEN
        UO.Print('Button not found')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 0 — индекс окна, 77 — пример ButtonID из инспектора. Для вашей формы нужен её реальный ID.

### Сначала проверить тип окна

```vb
# Сначала проверить тип окна
#
# Активирует существующую кнопку серверного гампа по строгому индексу окна и точному ButtonID.
#
# Integer (Boolean) — 1, если окно и кнопка найдены и локальное действие выполнено; 0, если нет
# окна/кнопки. Смена страницы тоже возвращает 1. Это не подтверждение обработки сервером.

SUB Main()
    # 0x12345678 — ожидаемый GumpID, 100 — ButtonID. Эти два числа относятся к разным пространствам
    # ID.

    IF UO.GetGumpID(0) = 0x12345678 THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 0x12345678 — ожидаемый GumpID, 100 — ButtonID. Эти два числа относятся к разным пространствам ID.

### Изменить флажок перед кнопкой

```vb
# Изменить флажок перед кнопкой
#
# Активирует существующую кнопку серверного гампа по строгому индексу окна и точному ButtonID.
#
# Integer (Boolean) — 1, если окно и кнопка найдены и локальное действие выполнено; 0, если нет
# окна/кнопки. Смена страницы тоже возвращает 1. Это не подтверждение обработки сервером.

SUB Main()
    # 33 — ID флажка, 1 — включить, 100 — ID кнопки. Состояние флажка попадёт в ответ только для
    # кнопки Activate.

    IF UO.NumGumpCheckBox(0, 33, 1) THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 33 — ID флажка, 1 — включить, 100 — ID кнопки. Состояние флажка попадёт в ответ только для кнопки Activate.

---

[ru](API-UO-NumGumpButton) · [en](API-UO-NumGumpButton-en) · [uk](API-UO-NumGumpButton-uk) · [de](API-UO-NumGumpButton-de) · [fr](API-UO-NumGumpButton-fr) · [it](API-UO-NumGumpButton-it) · [es](API-UO-NumGumpButton-es) · [zh-tw](API-UO-NumGumpButton-zh-tw) · [ja](API-UO-NumGumpButton-ja) · [ko](API-UO-NumGumpButton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
