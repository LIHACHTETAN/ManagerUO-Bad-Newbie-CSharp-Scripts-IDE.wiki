# UO.CloseClientUIWindow

**ClassicUO / Basic IDE**

[Home](Home) · [Все команды](Runtime-API-Alphabetical-Index) · [Константы и значения](Constants-and-Special-Values)

<!-- yoko-manual: 1 -->

Закрывает локальное окно клиента заданного вида для конкретного объекта. Например, можно убрать бумажную куклу персонажа, его статус или окно рюкзака. Команда не закрывает игровой клиент и не отвечает на кнопки серверного gump.

## Точный синтаксис

```text
UO.CloseClientUIWindow(UIWindowType:Any, ID:Any) -> Unit
```

Выберите одну из зарегистрированных форм. Параметры передаются позиционно. Any означает значение BASIC с преобразованием внутри команды; Unit — отсутствие возвращаемого значения.

## Параметры

- `UIWindowType` — Обязательный числовой код окна: 0 — paperdoll (экипировка), 1 — статус персонажа, 2 — профиль, 3 — контейнер. Это отдельный список из четырёх кодов, не graphic/type тела и не ID серверного gump. Другие числа не находят окно.
- `ID` — Serial объекта, которому принадлежит окно: self/serial персонажа для типов 0..2, backpack/serial контейнера для типа 3. Принимаются число, hex-строка или разрешаемый объектный алиас. Это не номер окна в списке InfoGumps. Неизвестный объектный алиас преобразуется в 0.

## Возвращает

Unit — значения нет. Вызов пишется отдельной строкой, без VAR result = и без IF UO.CloseClientUIWindow(...). Если подходящего открытого окна нет, ничего не происходит; команда не возвращает TRUE/FALSE.

## Поведение

- Оба параметра обязательны. Сравниваются и класс окна, и LocalSerial. Вызов с (3, self) не означает рюкзак: для рюкзака нужен backpack.
- Обход затрагивает открытые, ещё не уничтоженные окна данного типа/serial; все совпавшие окна закрываются на игровом потоке. Остальные окна остаются открытыми.
- Закрывается интерфейс, предметы из контейнера не удаляются, персонаж не исчезает из мира. Повторять безопасно: если окно уже закрыто, совпадения нет.
- Для серверных диалогов изучите [UO.CloseSimpleGump](API-UO-CloseSimpleGump) и [UO.NumGumpButton](API-UO-NumGumpButton); коды 0..3 этой команды там не применяются.

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. ExecuteClientApiCompatibility / CloseClientUIWindow

Преобразует код окна и serial, вызывает bridge.CloseClientWindow.

Возвращает Unit вне зависимости от наличия окна.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility / CloseClientUIWindow`.

#### 2. CloseClientWindow

В игровом потоке выбирает PaperDollGump, StatusGumpBase, ProfileGump или ContainerGump с тем же LocalSerial.

Для каждого совпадения вызывает Dispose; неподдерживаемый код не совпадает ни с одним окном.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseClientWindow`.

Ни один внутренний возврат или число закрытых окон не становится результатом BASIC-вызова.


## Примеры

### Пример 1. Убрать свою бумажную куклу

```vb
SUB Main()
    # 0 — paperdoll, self — serial своего персонажа.
    UO.CloseClientUIWindow(0, self)
END SUB
```

**Разбор параметров и выполнения:**

- Закрывается только окно экипировки своего персонажа; его статус, профиль и рюкзак остаются отдельными окнами.

### Пример 2. Закрыть окно рюкзака после работы с вещами

```vb
SUB Main()
    IF UO.Connected() AndAlso UO.Exists(backpack) THEN
        # 3 — контейнер. Передаём ID рюкзака, не ID персонажа.
        UO.CloseClientUIWindow(3, backpack)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Если рюкзак не был открыт, действие ничего не изменит. Эта команда не перемещает предметы и не возвращает результат.

### Пример 3. Убрать статус и профиль выбранного персонажа

```vb
SUB CloseMobilePanels(id)
    IF id = 0 OrElse NOT UO.Exists(id) THEN
        RETURN
    END IF
    # Одинаковый serial, но разные виды окон.
    UO.CloseClientUIWindow(1, id)
    UO.CloseClientUIWindow(2, id)
END SUB

SUB Main()
    # Сначала выберите персонажа обычным target в игре.
    VAR selected = ASC(UO.GetSerial("lasttarget"), 0)
    CloseMobilePanels(selected)
END SUB
```

**Разбор параметров и выполнения:**

- 1 — статус, 2 — профиль. id — serial выбранного mobile. ASC(text,0) здесь разбирает строковый serial в число с запасным 0. Пользовательская процедура ничего не обещает про наличие окна; оба вызова имеют Unit.
