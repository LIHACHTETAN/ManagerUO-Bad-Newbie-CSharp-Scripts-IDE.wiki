# UO.UOAMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Печатает локальное сообщение в ClassicUO с hue, установленным UO.FontColor. Подходит для уведомлений скрипта о запасах, состоянии маршрута или завершении этапа.

## Точный синтаксис

```text
UO.UOAMessage(text:Any) -> Unit
```

## Параметры

- `text` — Обязательный текст; Any преобразуется в строку. Для составного сообщения используйте строки и CStr(number). Нет параметров получателя или сетевого канала; пустая строка не сообщает об успехе операции.

## Возвращает

Unit: не возвращает текст, индекс журнала или TRUE/FALSE. Вызов выполняет локальный вывод; возвращаемого подтверждения отображения нет.

## Поведение

- Использует state.FontColor текущего runtime, изначально 0x03B2. Запись проходит через нижнюю область сообщений и журнал клиента, а также вывод IDE.
- Не отправляет речь на сервер, не вызывает всплывающее окно, не отправляет сообщение другому игроку. Обычный UO.Print имеет собственный цвет.
- Для цвета одного сообщения без смены state.FontColor можно использовать UO.Print(text,color).

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. ExecuteLegacyManualAlias

FontColor сохраняет числовое значение в state.FontColor; UOAMessage читает его и передаёт текст в bridge.Print.

Настройка принадлежит текущему runtime; результат обеих команд Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Print

Перегрузка Print(color,msg) приводит цвет к 16-битному hue.

Это локальный вывод клиента, не серверная речь персонажа.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Print`.

#### 3. PrintClientMessage

Передаёт текст в штатную нижнюю строку/журнал и дублирует сообщение в вывод IDE.

Наличие записи в IDE само по себе не проверяет фактический цвет отрисовки.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PrintClientMessage`.

Для одного сообщения без изменения состояния можно использовать UO.Print(text,color).


## Примеры

### Выделить предупреждение о запасах

```vb
SUB Main()
    # Hue используется следующими UOAMessage только в этом скрипте.
    UO.FontColor(0x0021)
    VAR first = UO.FindList("0x0EED", "backpack")
    IF first = "" THEN
        UO.UOAMessage("No gold in the loaded backpack")
    ELSE
        UO.UOAMessage("Gold units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 0x0021 — индекс hue; итоговый оттенок зависит от файлов hues клиента. Сообщение видно локально; его не произносит персонаж.

### Общая процедура цветного уведомления

```vb
SUB Main()
    Notice("Supplies checked", 0x0044)
    Notice("Restock needed", 0x0021)
END SUB

SUB Notice(text, hue)
    # hue — индекс цвета, text — локальное сообщение, не речь на сервере.
    UO.FontColor(hue)
    UO.UOAMessage(text)
END SUB
```

**Разбор параметров и выполнения:**

- Полная Notice принимает текст и hue. Последний установленный hue остаётся для следующего UOAMessage этого runtime. Встроенного FontColor() для чтения здесь нет.

### Вернуться к известному базовому цвету

```vb
SUB Main()
    VAR baseHue = 0x03B2
    TRY
        UO.FontColor(0x0021)
        UO.UOAMessage("Check the route before moving")
    FINALLY
        # Это заданная базовая настройка, а не чтение предыдущего цвета.
        UO.FontColor(baseHue)
    END TRY
    UO.UOAMessage("Ready")
    UO.Print("Regular Print keeps its own color")
END SUB
```

**Разбор параметров и выполнения:**

- 0x03B2 — начальное значение FontColor нового runtime. Finally возвращает именно выбранную базу при обычном завершении/обрабатываемой ошибке; оно не восстанавливает неизвестное прежнее значение.

---

[ru](API-UO-UOAMessage) · [en](API-UO-UOAMessage-en) · [uk](API-UO-UOAMessage-uk) · [de](API-UO-UOAMessage-de) · [fr](API-UO-UOAMessage-fr) · [it](API-UO-UOAMessage-it) · [es](API-UO-UOAMessage-es) · [zh-tw](API-UO-UOAMessage-zh-tw) · [ja](API-UO-UOAMessage-ja) · [ko](API-UO-UOAMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
