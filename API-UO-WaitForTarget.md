# UO.WaitForTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Ждёт появления активного курсора цели в пределах тайм-аута.

## Точный синтаксис

```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

## Параметры

- `MaxWaitTimeMS` — Максимальное ожидание в миллисекундах. Ноль и отрицательные значения дают одну немедленную проверку; это не бесконечное ожидание.

## Возвращает

Integer 1 — курсор был активен при проверке; 0 — тайм-аут без курсора. Локальный callback-прицел также удовлетворяет этой проверке. Это не подтверждение применения подготовленного WaitTarget: автоматический ответ может уже израсходовать курсор до проверки.

Это логический результат: 1 = TRUE, 0 = FALSE. После VAR result = команда(...) можно писать IF result = TRUE THEN или IF result = 1 THEN; для отрицательного результата — IF result = FALSE THEN или IF result = 0 THEN. TRUE/FALSE пишутся без кавычек. Вызовите команду один раз и сохраните результат: повторный вызов может повторить действие или прочитать уже изменившееся состояние.

## Поведение

- Проверка выполняется с паузами до 25 мс в потоке скрипта и может быть прервана его остановкой.
- Сам метод не создаёт прицел и не выбирает цель.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Ждёт появления активного курсора цели в пределах тайм-аута.

Зарегистрированные формы:
```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

Проверка выполняется с паузами до 25 мс в потоке скрипта и может быть прервана его остановкой.

Проверенный фрагмент C#:
```csharp
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. WaitUntilTargeting

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Сам метод не создаёт прицел и не выбирает цель.

Проверенный фрагмент C#:
```csharp
public int WaitUntilTargeting(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (IsTargeting() != 0) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WaitUntilTargeting`.

Integer 1 — курсор был активен при проверке; 0 — тайм-аут без курсора. Локальный callback-прицел также удовлетворяет этой проверке. Это не подтверждение применения подготовленного WaitTarget: автоматический ответ может уже израсходовать курсор до проверки.


## Примеры

### Ожидать прицел навыка

```vb
# Ожидать прицел навыка
#
# Ждёт появления активного курсора цели в пределах тайм-аута.
#
# Integer 1 — курсор был активен при проверке; 0 — тайм-аут без курсора. Локальный
# callback-прицел также удовлетворяет этой проверке. Это не подтверждение применения
# подготовленного WaitTarget: автоматический ответ может уже израсходовать курсор до проверки.

SUB Main()
    # MaxWaitTimeMS=3000, затем выбирается self.
    # WaitTargetSelf заранее не ставится: этот пример отвечает явно.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- MaxWaitTimeMS=3000, затем выбирается self.
- WaitTargetSelf заранее не ставится: этот пример отвечает явно.

### Одна проверка

```vb
# Одна проверка
#
# Ждёт появления активного курсора цели в пределах тайм-аута.
#
# Integer 1 — курсор был активен при проверке; 0 — тайм-аут без курсора. Локальный
# callback-прицел также удовлетворяет этой проверке. Это не подтверждение применения
# подготовленного WaitTarget: автоматический ответ может уже израсходовать курсор до проверки.

SUB Main()
    # MaxWaitTimeMS=0.
    # ready — 1 или 0; никакой длительной паузы нет.

    VAR ready = UO.WaitForTarget(0)
    UO.Print(STR(ready))
END SUB
```

**Разбор параметров и выполнения:**

- MaxWaitTimeMS=0.
- ready — 1 или 0; никакой длительной паузы нет.

### Обработать тайм-аут

```vb
# Обработать тайм-аут
#
# Ждёт появления активного курсора цели в пределах тайм-аута.
#
# Integer 1 — курсор был активен при проверке; 0 — тайм-аут без курсора. Локальный
# callback-прицел также удовлетворяет этой проверке. Это не подтверждение применения
# подготовленного WaitTarget: автоматический ответ может уже израсходовать курсор до проверки.

SUB Main()
    # 500 — половина секунды.
    # Отсутствие прицела может означать отказ действия или его автоматическую обработку: сверяйте
    # игровой журнал.

    IF UO.WaitForTarget(500) = 0 THEN
        UO.CancelWaitTarget()
        UO.Print('Cursor did not arrive')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 500 — половина секунды.
- Отсутствие прицела может означать отказ действия или его автоматическую обработку: сверяйте игровой журнал.

---

[ru](API-UO-WaitForTarget) · [en](API-UO-WaitForTarget-en) · [uk](API-UO-WaitForTarget-uk) · [de](API-UO-WaitForTarget-de) · [fr](API-UO-WaitForTarget-fr) · [it](API-UO-WaitForTarget-it) · [es](API-UO-WaitForTarget-es) · [zh-tw](API-UO-WaitForTarget-zh-tw) · [ja](API-UO-WaitForTarget-ja) · [ko](API-UO-WaitForTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
