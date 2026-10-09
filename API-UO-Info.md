# UO.Info

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Показывает сведения о загруженном предмете или персонаже: serial, graphic/type, цвет, координаты и свойства объекта.

## Точный синтаксис

```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

## Параметры

- `object` — Serial конкретного предмета/персонажа: число, hex/десятичная строка, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus либо сохранённое имя AddObject. Это не type. Объект должен быть загружен; перед действием проверяйте Exists. В форме без аргумента обычная процедура использует lasttarget; интерактивная команда предлагает выбрать объект мышью.

## Возвращает

Unit — возвращаемого значения нет. Результат нельзя присвоить как serial, graphic/type, количество или true/false. Информация выводится в интерфейс/журнал, а не возвращается скрипту.

## Поведение

- В командной строке/командном макросе info без аргумента открывает прицел, затем окно Basic Object Information и сообщение. info serial сразу открывает окно и выводит сведения без прицела.
- В обычном SUB/FUNCTION, в том числе из AutoLoad, Info выводит текст в журнал и не создаёт окно или ручной прицел. Для программного чтения отдельных значений используйте GetSerial/GetGraphic/GetX/GetQuantity и другие getters.
- Тип объекта определяет дополнительные поля: у предмета есть Container, Layer, Amount; у персонажа — HP/Mana/Stamina, notoriety и другие состояния. Недоступный объект даёт сообщение, а не сведения о другом объекте.
- Info относится к объектам; InfoGump/InfoGumps — к серверным окнам, InfoTile — к земле/статике.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Показывает сведения о загруженном предмете или персонаже: serial, graphic/type, цвет, координаты и свойства объекта.

Зарегистрированные формы:
```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

В командной строке/командном макросе info без аргумента открывает прицел, затем окно Basic Object Information и сообщение. info serial сразу открывает окно и выводит сведения без прицела.

Проверенный фрагмент C#:
```csharp
case "info":
                {
                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)
                        break;
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage(bridge.GetObjectInfoText(id));
                    break;
                }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveObjectInfoTarget

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

В обычном SUB/FUNCTION, в том числе из AutoLoad, Info выводит текст в журнал и не создаёт окно или ручной прицел. Для программного чтения отдельных значений используйте GetSerial/GetGraphic/GetX/GetQuantity и другие getters.

Проверенный фрагмент C#:
```csharp
public int RequestInteractiveObjectInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected is Entity;
                    string result = valid
                        ? FormatObjectInfo((Entity)selected)
                        : "UO.Info: select an item or mobile; the selected target is not an object.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Object Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.Info: target an item or mobile.");
                return 1;
            });
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequestInteractiveObjectInfoTarget`.

#### 3. GetObjectInfoText

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Тип объекта определяет дополнительные поля: у предмета есть Container, Layer, Amount; у персонажа — HP/Mana/Stamina, notoriety и другие состояния. Недоступный объект даёт сообщение, а не сведения о другом объекте.

Проверенный фрагмент C#:
```csharp
public string GetObjectInfoText(int id) => Invoke(() =>
        {
            uint serial = unchecked((uint)id);
            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)
                return $"UO.Info: object is unavailable: 0x{serial:X8}";

            string result = FormatObjectInfo(entity);
            OpenInteractiveInfoGump("Basic Object Information", result);
            return result;
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetObjectInfoText`.

Unit — возвращаемого значения нет. Результат нельзя присвоить как serial, graphic/type, количество или true/false. Информация выводится в интерфейс/журнал, а не возвращается скрипту.


## Примеры

### Сведения о себе из скрипта

```vb
# Сведения о себе из скрипта
#
# Показывает сведения о загруженном предмете или персонаже: serial, graphic/type, цвет,
# координаты и свойства объекта.
#
# Unit — возвращаемого значения нет. Результат нельзя присвоить как serial, graphic/type,
# количество или true/false. Информация выводится в интерфейс/журнал, а не возвращается скрипту.

SUB Main()
    # object=self — собственный персонаж.
    # Текст выводится в журнал. У Info нет возвращаемой строки.

    UO.Info('self')
END SUB
```

**Разбор параметров и выполнения:**

- object=self — собственный персонаж.
- Текст выводится в журнал. У Info нет возвращаемой строки.

### Проверить именованный объект

```vb
# Проверить именованный объект
#
# Показывает сведения о загруженном предмете или персонаже: serial, graphic/type, цвет,
# координаты и свойства объекта.
#
# Unit — возвращаемого значения нет. Результат нельзя присвоить как serial, graphic/type,
# количество или true/false. Информация выводится в интерфейс/журнал, а не возвращается скрипту.

SUB Main()
    # chest должен быть задан через AddObject; это serial сундука.
    # Exists предотвращает запрос сведений об отсутствующем объекте.

    IF UO.Exists('chest') THEN
        UO.Info('chest')
    ELSE
        UO.Print('Chest is not loaded')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- chest должен быть задан через AddObject; это serial сундука.
- Exists предотвращает запрос сведений об отсутствующем объекте.

### Последняя цель и отдельное чтение type

```vb
# Последняя цель и отдельное чтение type
#
# Показывает сведения о загруженном предмете или персонаже: serial, graphic/type, цвет,
# координаты и свойства объекта.
#
# Unit — возвращаемого значения нет. Результат нельзя присвоить как serial, graphic/type,
# количество или true/false. Информация выводится в интерфейс/журнал, а не возвращается скрипту.

SUB Main()
    # Info() в этой процедуре выбирает lasttarget.
    # GetGraphic отдельно возвращает числовой graphic/type. Сам Info ничего не возвращает.

    IF UO.Exists('lasttarget') THEN
        UO.Info()
        VAR graphic = UO.GetGraphic('lasttarget')
        UO.Print(UO.Int2Hex(graphic))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Info() в этой процедуре выбирает lasttarget.
- GetGraphic отдельно возвращает числовой graphic/type. Сам Info ничего не возвращает.

---

[ru](API-UO-Info) · [en](API-UO-Info-en) · [uk](API-UO-Info-uk) · [de](API-UO-Info-de) · [fr](API-UO-Info-fr) · [it](API-UO-Info-it) · [es](API-UO-Info-es) · [zh-tw](API-UO-Info-zh-tw) · [ja](API-UO-Info-ja) · [ko](API-UO-Info-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
