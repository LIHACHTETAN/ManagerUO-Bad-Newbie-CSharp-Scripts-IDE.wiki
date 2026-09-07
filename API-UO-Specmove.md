# UO.Specmove

**ClassicUO / Yoko Injection 51.0.1**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Команды движения](Runtime-API-12-Movement-Commands)

Посылает один шаг: direction нормализуется через AND 7, необязательный running включает бег. Это не построение маршрута к координатам.

## Синтаксис

```text
UO.Specmove(direction:Any) -> Unit
UO.Specmove(direction:Any, running:Any) -> Unit
```

Регистр имени не важен. `Any` — динамическое значение Yoko; `Unit` — отсутствие возвращаемого значения. `Integer` — знаковое 32-битное число, `Decimal` — число с плавающей точкой. [Правила типов, serial, индексов и ожиданий](Runtime-API-Usage).

## Параметры

| Имя | Назначение |
| --- | --- |
| `direction` | Позиционный аргумент этой перегрузки. Подробности использования указаны в описании/фактической ветви runtime ниже. |
| `running` | Boolean movement flag. TRUE requests running steps where the client/server allow it. |

Параметры обязательны внутри каждой показанной сигнатуры. Опустить аргумент можно только при наличии более короткой перегрузки; пропуск позиции посередине не подразумевается.

## Примеры

Каждый блок — отдельный пример. Перед игровым действием замените демонстрационные serial, графику, координаты и имена на свои. Примеры перегрузок показывают порядок аргументов; допустимые значения определяются описанием команды. `Unit` нельзя трактовать как подтверждение успеха.

### 1. Прямой вызов

```vb
UO.Specmove(1)
```

### 2. Расширенная перегрузка: 2 аргументов

```vb
VAR arg1 = 1 # direction
VAR arg2 = 1 # running
UO.Specmove(arg1, arg2)
```

### 3. Условный вызов из игрового скрипта

```vb
IF UO.Connected THEN
    VAR arg1 = 1 # direction
    UO.Specmove(arg1)
END IF
```

### 4. Повторное использование через процедуру

```vb
SUB RunAction()
    VAR arg1 = 1 # direction
    UO.Specmove(arg1)
END SUB
# Запуск процедуры выполняет действие:
RunAction()
```

<details>
<summary>Реализация и проверка контракта 51.0.1</summary>

- `InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass62_0.<RegisterLegacyManualAliases>b__1`

Соответствующая ветвь совместимого обработчика в `InjectionApiUO.cs`. `Arg(i)`/`Text(i)` читают позицию с нуля; `bridge` обращается к клиенту. Прямые типизированные перегрузки перечислены выше и могут иметь отдельный маршрут.

```csharp
bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0); break;
```

[Источник реестра и отчёт сверки](Runtime-API-Audit). Примеры проверяются загрузчиком/парсером включённого runtime. Действия на игровом сервере этой проверкой не исполняются.

</details>
