# UO.UseSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Просит сервер применить навык по названию. Ровно один параметр: skillName. UO.UseSkill("Hiding") пытается скрыть собственного персонажа. Если навыку нужна цель, выберите её игровым прицелом или заранее отдельной командой WaitTargetObject.

## Точный синтаксис

```text
UO.UseSkill(skillName:String) -> Integer
```

## Параметры

- `skillName` — Обязательная строка — точное английское имя навыка, например "Hiding", "Anatomy" или "Meditation". Регистр не важен; пробелы и подчёркивания автоматически не исправляются. Номер навыка, serial, self, расстояние, notoriety, maxZ и ожидание сюда не передаются. [Все имена](Skill-Catalog).

## Возвращает

Integer: 1/TRUE — клиент принял запрос; 0/FALSE — неизвестное имя либо локальный отказ. Это не успешный результат навыка, рост навыка или признак скрытности. Для скрытности читайте Hidden(). Можно писать IF UO.UseSkill("Hiding") THEN либо сравнивать с 1/TRUE. Отсутствующий или лишний аргумент — ошибка вызова.

## Поведение

- Единственная форма: UO.UseSkill(skillName). Второго и последующих параметров нет. Поиск, цель и ожидание выполняются другими командами.
- Hiding и Meditation не требуют выбора другого объекта. Не готовьте для них WaitTargetObject: оставшаяся очередь может ответить следующему постороннему прицелу.
- Anatomy использует прицел. Вызовите UseSkill("Anatomy") и выберите персонажа мышкой. Для автоматического ответа сначала выполните WaitTargetObject, затем UseSkill: так не пропустите быстрый ответ сервера.
- UseSkill не создаёт и не очищает очередь target. Если вы подготовили ответ, очистите его CancelWaitTarget при отказе/тайм-ауте. Другие сценарии с прицелом одновременно не запускайте.
- Poisoning, Provocation и другие многошаговые навыки требуют отдельной обработки дополнительных целей/инструментов. Один заранее выбранный объект не завершает любой навык.
- Название в словаре не гарантирует применение без инструмента. Для добычи нужен инструмент; заклинания вызываются Cast. Правила и успешность определяет сервер.
- Принятый запрос обновляет TicksSkill. Команда не ждёт скрытность, эффект, повышение навыка или расходование очереди.

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. ConvertSkillName

Ищет имя без учёта регистра во встроенном словаре.

Не преобразует номер в название.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSkillName`.

#### 2. UseSkillCore

Разрешает имя, вызывает bridge и при принятии обновляет TicksSkill.

Не ищет персонажа и не меняет target.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseSkillCore`.

#### 3. UseSkill

Проверяет соединение и передаёт запрос GameActions.UseSkill на игровой поток.

Принятие не доказывает успех на сервере.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseSkill`.

Ниже самостоятельные сценарии. UseSkill всегда получает только название.


## Примеры

### Скрыться через Hiding

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() OrElse UO.Hidden() THEN
        RETURN
    END IF
    IF NOT UO.UseSkill("Hiding") THEN
        UO.Print("Hiding request rejected")
        RETURN
    END IF
    # Пауза примера, а не параметр навыка.
    WAIT(1000)
    IF UO.Hidden() THEN
        UO.Print("Character is hidden")
    ELSE
        UO.Print("Not hidden yet; check the game journal")
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Hiding — единственный аргумент. WAIT(1000) даёт время для ответа; Hidden читает полученный флаг. Возврат 1 у UseSkill ещё не означает, что вы скрылись.

### Anatomy с отдельно подготовленной целью

```vb
SUB Main()
    # Сначала выберите нужного персонажа игровым прицелом.
    VAR mobile = ASC(UO.GetSerial("lasttarget"), 0)
    IF mobile <= 0 OrElse mobile >= 0x40000000 OrElse NOT UO.Exists(mobile) THEN
        RETURN
    END IF
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(mobile)
        IF UO.UseSkill("Anatomy") THEN
            WAIT(1500)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Разбор параметров и выполнения:**

- Anatomy — единственный параметр UseSkill; mobile относится к WaitTargetObject. ASC переводит hex-строку GetSerial в число для проверки диапазона. 1500 — миллисекунды ожидания в примере. Finally убирает оставшуюся очередь; результат Anatomy смотрите в игре.

### Meditation и наблюдение за маной

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    VAR before = UO.Mana()
    IF NOT UO.UseSkill("Meditation") THEN
        UO.Print("Meditation request rejected")
        RETURN
    END IF
    # Не мешайте медитации движением и другими действиями.
    WAIT(2000)
    IF UO.Mana() > before THEN
        UO.Print("Mana increased")
    ELSE
        UO.Print("No mana increase observed yet")
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Meditation вызывается без цели. before хранит прежнюю ману, 2000 — период наблюдения. Рост маны может иметь другие причины; это не доказательство медитации и не обещание фиксированной скорости восстановления.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-UseSkill) · [en](API-UO-UseSkill-en) · [uk](API-UO-UseSkill-uk) · [de](API-UO-UseSkill-de) · [fr](API-UO-UseSkill-fr) · [it](API-UO-UseSkill-it) · [es](API-UO-UseSkill-es) · [zh-tw](API-UO-UseSkill-zh-tw) · [ja](API-UO-UseSkill-ja) · [ko](API-UO-UseSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
