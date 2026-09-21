# ground

[Constants & Special Values](Constants-and-Special-Values) · [Правила типов и результатов](Runtime-API-Usage)

<!-- yoko-manual: 1 -->

`ground` — строковый селектор земли/загруженных предметов мира для команд поиска, содержимого и переноса.

## Точный синтаксис

```text
ground -> String (чтение без скобок)
```

Значение читается без круглых скобок. Способы передачи в команды и отличие от числового ID описаны ниже.

## Параметры

Параметров нет.

## Возвращает

String "ground" при чтении без скобок. Отдельная функция UO.Ground() возвращает Integer 0. Оба варианта принимаются соответствующими параметрами; это не команда движения и не результат успеха.

## Поведение

- Для FindType(type, color, ground) выбирает поиск в мире. GetContent(ground) возвращает загруженные предметы непосредственно на земле: не mobiles, не статики и не land-тайлы.
- GetContent(ground) не использует радиус поиска FindDistance/FindVertical; при необходимости проверяйте расстояние каждого элемента. Поиск FindType имеет собственные фильтры.
- В MoveItem(item, amount, ground, X, Y, Z) назначение — мировая клетка. X/Y/Z здесь не координаты внутри окна сундука. amount=0 означает весь стек выбранного item.
- GetContent(0) также выбирает землю. Поэтому нельзя передавать сюда непроверенный нулевой ID отсутствующего контейнера, если вы собирались читать именно контейнер.

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. AddFilterValue

Регистрирует ground как строковое значение.

Чтение само не создаёт запроса.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddFilterValue`.

#### 2. ConvertContainer

В поиске преобразует ground/явный 0 во внутреннее обозначение области мира.

Это адаптация поиска, а не номер контейнера на сервере.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertContainer`.

#### 3. GetContent

Для нулевого селектора выбирает неуничтоженные Items с OnGround.

Возвращает массив загруженных ID. Не запрашивает предметы за пределами доступных данных.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetContent`.

Ни один селектор сам по себе не подтверждает успешное действие сервера.


## Примеры

### Пример 1. Просмотреть загруженные предметы на земле рядом

```vb
SUB Main()
    VAR items = UO.GetContent(ground)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        # GetContent не фильтрует дистанцию; делаем это явно.
        IF UO.GetDistance(item) <= 3 THEN
            UO.Print(UO.GetName(item) + " | " + CStr(item))
        END IF
        i = i + 1
    WEND
END SUB
```

**Разбор параметров и выполнения:**

- ground выбирает предметы мира. Число 3 — проверка расстояния в клетках после получения массива; статики в массив не входят.

### Пример 2. Найти золото на земле

```vb
SUB Main()
    # type=золото, color=-1 означает любой цвет, container=ground.
    VAR found = UO.FindType(0x0EED, -1, ground)
    IF found = "" THEN
        UO.Print("No matching ground item")
        RETURN
    END IF
    UO.Print("Ground gold ID: " + found)
END SUB
```

**Разбор параметров и выполнения:**

- FindType в этой форме возвращает hex-строку или пустую строку. Это не команда подбора и не перемещение персонажа.

### Пример 3. Положить известный предмет на клетку персонажа

```vb
SUB Main()
    # Перед запуском выберите доступный для перемещения предмет, а не mobile.
    VAR item = lasttarget
    IF item = 0 THEN
        UO.Print("Item not selected")
        RETURN
    END IF
    IF UO.IsObjectExists(item) = FALSE THEN
        UO.Print("Item is not loaded")
        RETURN
    END IF
    VAR x = UO.GetX(self)
    VAR y = UO.GetY(self)
    VAR z = UO.GetZ(self)
    # amount=0: весь стек; ground: земля; x/y/z: мировые координаты.
    VAR accepted = UO.MoveItem(item, 0, ground, x, y, z)
    UO.Print("Transfer request accepted: " + CStr(accepted))
END SUB
```

**Разбор параметров и выполнения:**

- item — serial, 0 — весь стек, ground — место назначения, x/y/z — клетка своего персонажа.
- MoveItem возвращает принятие запроса клиентом (1/0), а не подтверждение окончательного переноса сервером. Этот пример выполняет игровое действие.

Проверка примеров: скрипты загружены и выполнены в тестовом окружении движка с известными объектами и без выбранной цели/слоя. Отдельно проверены границы расстояния и высоты. Это не тест торговли на игровом сервере.
