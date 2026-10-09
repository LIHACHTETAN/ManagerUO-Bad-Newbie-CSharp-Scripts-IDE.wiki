# UO.InfoGumps

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Без аргумента открывает список активных серверных гампов; с аргументом — подробный инспектор выбранного гампа.

## Точный синтаксис

```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

## Параметры

- `gump` — Необязательный селектор окна. Integer или числовая строка: сначала ищется точное совпадение GumpID/serial, затем индекс с 0. -1 — выбранный этим скриптом гамп, а если его нет — последний в текущем списке. Другие отрицательные Integer сохраняют 32-битный ID. Это селектор, в отличие от строгого GumpIndex в NumGump*.

## Возвращает

Unit — ничего не возвращает. Нельзя интерпретировать результат как подтверждение сервера или Boolean.

## Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Инспектор показывает serial/GumpID, положение, размеры, страницы, кнопки и их ButtonID, переключатели, поля ввода и дерево контролов. Текст можно выделять и копировать.
- InfoGump без аргументов использует выбранное/последнее окно. InfoGumps без аргументов показывает таблицу индексов и ID всех окон. Аргумент у обеих команд открывает подробный инспектор одного окна.
- Открытие подробного инспектора делает исследуемый гамп выбранным для SendGumpSelect(buttonId). При отсутствии окна выводится сообщение; это не возвращает Boolean.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. InfoGumps

Без аргумента открывает список активных серверных гампов; с аргументом — подробный инспектор выбранного гампа.

Зарегистрированные формы:
```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.

Проверенный фрагмент C#:
```csharp
public void InfoGumps()
        {
            bridge.ShowGumpListInspector();
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `InfoGumps`.

#### 2. InfoGumps

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Инспектор показывает serial/GumpID, положение, размеры, страницы, кнопки и их ButtonID, переключатели, поля ввода и дерево контролов. Текст можно выделять и копировать.

Проверенный фрагмент C#:
```csharp
public void InfoGumps(InjectionValue gump)
        {
            InfoGump(gump);
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `InfoGumps`.

#### 3. ShowGumpListInspector

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

InfoGump без аргументов использует выбранное/последнее окно. InfoGumps без аргументов показывает таблицу индексов и ID всех окон. Аргумент у обеих команд открывает подробный инспектор одного окна.

Проверенный фрагмент C#:
```csharp
public int ShowGumpListInspector() => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            var document = new StringBuilder();
            document.AppendLine("_____ Active Server Gumps _____");
            document.AppendLine($"Count={gumps.Count}");
            document.AppendLine();

            for (int index = 0; index < gumps.Count; index++)
            {
                Gump gump = gumps[index];
                document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} "
                    + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} "
                    + $"Controls={Descendants(gump).Count()}");
            }

            // InfoGumps is likewise an explicit UI command and must open from
            // scripts/AutoLoad as well as chat/macro interactive runtimes.
            _infoGumpOpener(_world, "Basic Active Gumps", document.ToString());
            return gumps.Count;
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ShowGumpListInspector`.

Unit — ничего не возвращает. Нельзя интерпретировать результат как подтверждение сервера или Boolean.


## Примеры

### Открыть инспектор

```vb
# Открыть инспектор
#
# Без аргумента открывает список активных серверных гампов; с аргументом — подробный инспектор
# выбранного гампа.
#
# Unit — ничего не возвращает. Нельзя интерпретировать результат как подтверждение сервера или
# Boolean.

SUB Main()
    # Аргументов нет: InfoGump показывает выбранное/последнее окно, InfoGumps — список окон.

    UO.InfoGumps()
END SUB
```

**Разбор параметров и выполнения:**

- Аргументов нет: InfoGump показывает выбранное/последнее окно, InfoGumps — список окон.

### Исследовать конкретный ID

```vb
# Исследовать конкретный ID
#
# Без аргумента открывает список активных серверных гампов; с аргументом — подробный инспектор
# выбранного гампа.
#
# Unit — ничего не возвращает. Нельзя интерпретировать результат как подтверждение сервера или
# Boolean.

SUB Main()
    # 0x87654321 — пример ID со старшим битом. Он сравнивается точно, а не заменяется последним
    # окном.

    UO.InfoGumps(0x87654321)
END SUB
```

**Разбор параметров и выполнения:**

- 0x87654321 — пример ID со старшим битом. Он сравнивается точно, а не заменяется последним окном.

### Посмотреть список, затем конкретное окно

```vb
# Посмотреть список, затем конкретное окно
#
# Без аргумента открывает список активных серверных гампов; с аргументом — подробный инспектор
# выбранного гампа.
#
# Unit — ничего не возвращает. Нельзя интерпретировать результат как подтверждение сервера или
# Boolean.

SUB Main()
    # Первый вызов показывает список. Затем читается GumpID первого окна и открывается подробный
    # инспектор; при одинаковых ID будет выбрано первое совпадение.

    UO.InfoGumps()
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.InfoGump(id)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Первый вызов показывает список. Затем читается GumpID первого окна и открывается подробный инспектор; при одинаковых ID будет выбрано первое совпадение.

---

[ru](API-UO-InfoGumps) · [en](API-UO-InfoGumps-en) · [uk](API-UO-InfoGumps-uk) · [de](API-UO-InfoGumps-de) · [fr](API-UO-InfoGumps-fr) · [it](API-UO-InfoGumps-it) · [es](API-UO-InfoGumps-es) · [zh-tw](API-UO-InfoGumps-zh-tw) · [ja](API-UO-InfoGumps-ja) · [ko](API-UO-InfoGumps-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
