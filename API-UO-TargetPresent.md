# UO.TargetPresent

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Прицел и цели](Runtime-API-30-Targeting)

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->

Проверяет наличие активного курсора выбора цели в клиенте.

## Точный синтаксис

```text
UO.TargetPresent() -> Any
```

Выберите одну из зарегистрированных форм. Параметры передаются позиционно. Any означает значение BASIC с преобразованием внутри команды; Unit — отсутствие возвращаемого значения.

## Параметры

Параметров нет.

## Возвращает

Integer 1 — TargetManager.IsTargeting установлен; 0 — активного курсора нет. Учитывается и локальный callback-прицел. Это не serial и не состояние очереди WaitTarget.

## Поведение

- Читает состояние один раз; не ждёт появления курсора.
- Для ожидания серверного прицела после игрового действия используйте WaitForTarget. Для результата локального ClientRequest* — WaitForClientTargetResponse.

## Примеры

### Пример 1. Показать состояние

```vb
SUB Main()
    UO.Print(STR(UO.TargetPresent()))
END SUB
```

**Разбор параметров и выполнения:**

- Аргументов нет.
- Выводится 1 или 0.

### Пример 2. Отменить открытый курсор

```vb
SUB Main()
    IF UO.TargetPresent() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Условие проверяет активный курсор.
- CancelTarget в этом клиенте также очищает подготовленные ответы.

### Пример 3. После запроса игрового действия

```vb
SUB Main()
    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        IF UO.TargetPresent() THEN
            UO.TargetToObject('self')
        END IF
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- UseSkill запрашивает навык, WaitForTarget ждёт до 3000 мс.
- TargetToObject отвечает только на активный серверный target; при тайм-ауте ветка не выполняется.
