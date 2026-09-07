# UO.WaitTargetSelf

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Прицел и цели](Runtime-API-30-Targeting)

Ставит текущего персонажа в очередь ответа на серверный прицел. Эквивалент WaitTargetObject("self").

## Синтаксис

```text
UO.WaitTargetSelf() -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Практический пример

```vb
UO.WaitTargetSelf()
```

### 2. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    UO.WaitTargetSelf()
END IF
```

### 3. Повторное использование через процедуру

```vb
SUB RunAction()
    UO.WaitTargetSelf()
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
