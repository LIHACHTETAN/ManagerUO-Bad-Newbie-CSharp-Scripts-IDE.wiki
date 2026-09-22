# UO.Cast

**ClassicUO / Basic IDE**

[Home](Home) · [Все команды](Runtime-API-Alphabetical-Index) · [Каталоги](Reference-Catalogs)

<!-- yoko-manual: 1 -->

Запрашивает применение заклинания по названию. Ровно один параметр: spellName, например UO.Cast("Heal"). Цель выбирается отдельно: мышкой появившимся прицелом либо через WaitTargetObject перед Cast. Принятие запроса не подтверждает успешный эффект.

## Точный синтаксис

```text
UO.Cast(spellName:String) -> Integer
```

Единственная форма вызова: ровно одно название в кавычках. Дополнительных параметров нет.

## Параметры

- `spellName` — Обязательная строка — английское название заклинания в кавычках: "Heal", "Cure", "Greater Heal". Имена не переводятся вместе с интерфейсом. Словарь также распознаёт встроенные алиасы и слова заклинаний. Числовой ID, включая строку "29", target, расстояние, notoriety, maxZ и ожидание не являются параметрами Cast. [Все имена и школы](Spell-Catalog).

## Возвращает

Integer: 1/TRUE — клиент принял запрос; 0/FALSE — название не распознано либо запрос локально отклонён. Можно писать IF UO.Cast("Heal") THEN либо сравнивать с 1/TRUE. Это не ID заклинания и не подтверждение лечения/урона. Отсутствующий или лишний аргумент вызывает ошибку. Прицел и завершение заклинания команда не ожидает.

## Поведение

- Единственная форма: UO.Cast(spellName). Второго и следующих аргументов нет. Поиск цели, подготовка ответа, ожидание и очистка выполняются отдельными командами.
- Для ручного выбора очистите свою прежнюю очередь CancelWaitTarget, вызовите Cast и щёлкните нужный объект прицелом. Сам Cast очередь не очищает: сценарий мог подготовить её заранее.
- Для автоматической цели сначала вызовите WaitTargetObject(serial/алиас), затем Cast(name). Такой порядок позволяет ответить на быстрый прицел сервера. Для заклинаний без прицела ответ не подготавливайте.
- Сервер определяет доступность заклинания, ресурсы, допустимую цель, дальность и эффект. Положительный результат подтверждает только локальное принятие запроса.
- Подготовленная очередь может остаться при отказе сервера без прицела. Удалите её CancelWaitTarget после ограниченного ожидания или локального отказа. Не запускайте параллельно другие сценарии с target.
- Принятый запрос обновляет TicksSpell. Cast не ждёт анимацию, лечение или изменение HP. Каталожный ID объясняет внутренний протокол, но не заменяет название в аргументе.

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. Cast

Отвергает числовое обозначение вместо названия и вызывает CastCore.

Возвращает 1/0; параметры target не зарегистрированы.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Cast`.

#### 2. ConvertSpellName

Разрешает имя/алиас по книгам клиента и встроенному словарю.

Внутренний ID используется при отправке.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSpellName`.

#### 3. CastCore

Вызывает bridge.Cast и обновляет TicksSpell при принятии.

Очередь цели не изменяет.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastCore`.

#### 4. Cast

Проверяет ID, соединение и смерть, передаёт CastSpell на игровой поток.

Принятие запроса не подтверждает эффект.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Cast`.

CastAtObject ниже — полностью приведённая пользовательская функция. У неё собственные параметры, а UO.Cast внутри получает только одно название.


## Примеры

### Пример 1. Cure: выбрать цель мышкой

```vb
# Cure: выбрать цель мышкой
#
# Запрашивает применение заклинания по названию. Ровно один параметр: spellName, например
# UO.Cast("Heal"). Цель выбирается отдельно: мышкой появившимся прицелом либо через
# WaitTargetObject перед Cast. Принятие запроса не подтверждает успешный эффект.
#
# Integer: 1/TRUE — клиент принял запрос; 0/FALSE — название не распознано либо запрос локально
# отклонён. Можно писать IF UO.Cast("Heal") THEN либо сравнивать с 1/TRUE. Это не ID заклинания
# и не подтверждение лечения/урона. Отсутствующий или лишний аргумент вызывает ошибку. Прицел и
# завершение заклинания команда не ожидает.

SUB Main()
    # Cure — единственный аргумент Cast. После запуска выберите персонажа игровым прицелом.
    # Серверный отказ и результат проверяйте в игре.

    UO.CancelWaitTarget()
    IF UO.Cast("Cure") THEN
        UO.Print("Choose the character with the spell cursor")
    ELSE
        UO.Print("Cure request rejected")
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Cure — единственный аргумент Cast. После запуска выберите персонажа игровым прицелом. Серверный отказ и результат проверяйте в игре.

### Пример 2. Heal: отдельная цель на себя

```vb
SUB Main()
    UO.CancelWaitTarget()
    TRY
        # Цель задаётся другой командой до запроса каста.
        UO.WaitTargetObject("self")
        IF UO.Cast("Heal") THEN
            WAIT(3000)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Разбор параметров и выполнения:**

- self — аргумент WaitTargetObject; Heal — единственный аргумент Cast. 3000 — три секунды для прицела в этом примере, не гарантия завершения лечения. Finally удаляет оставшийся ответ и при отказе.

### Пример 3. Полная функция для выбранного союзника

```vb
SUB Main()
    # Сначала выберите персонажа, которого собираетесь лечить.
    VAR target = ASC(UO.GetSerial("lasttarget"), 0)
    IF CastAtObject("Greater Heal", target, 4000) THEN
        UO.Print("Request sent; verify healing in the game")
    END IF
END SUB

FUNCTION CastAtObject(spellName, target, cleanupDelayMs)
    IF NOT UO.Connected() OrElse UO.Dead() OrElse target <= 0 OrElse NOT UO.Exists(target) THEN
        RETURN FALSE
    END IF
    VAR accepted = FALSE
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(target)
        accepted = UO.Cast(spellName)
        IF accepted THEN
            WAIT(cleanupDelayMs)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
    RETURN accepted
END FUNCTION
```

**Разбор параметров и выполнения:**

- spellName, target, cleanupDelayMs — параметры вашей функции CastAtObject, не перегрузка UO.Cast. Внутри Cast принимает только spellName. ASC переводит строковый ID в число; 4000 — задержка очистки очереди. TRUE означает принятие запроса, не успех лечения.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)
