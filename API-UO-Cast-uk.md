# UO.Cast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує застосування заклинання за назвою. Рівно один параметр: spellName, наприклад, UO.Cast("Heal"). Мета вибирається окремо: мишкою прицілом, що з'явився, або через WaitTargetObject перед Cast. Прийняття запиту не підтверджує успішного ефекту.

## Точний синтаксис

```text
UO.Cast(spellName:String) -> Integer
```

## Параметри

- `spellName` — Обов'язковий рядок - англійська назва заклинання в лапках: "Heal", "Cure", "Greater Heal". Імена не перекладаються разом із інтерфейсом. Словник також розпізнає вбудовані аліаси та слова заклинань. Числовий ID, включаючи рядок "29", target, відстань, notoriety, maxZ та очікування не є параметрами Cast. [Всі імена та школи](Spell-Catalog).

## Повертає

Integer: 1/TRUE - клієнт прийняв запит; 0/FALSE - назва не розпізнана або запит локально відхилений. Можна писати IF UO.Cast("Heal") THEN або порівнювати з 1/TRUE. Це не заклинання ID і не підтвердження лікування/урону. Відсутній чи зайвий аргумент викликає помилку. Приціл та завершення заклинання команда не чекає.

## Поведінка

- Єдина форма: UO.Cast(spellName). Другого та наступних аргументів немає. Пошук мети, підготовка відповіді, очікування та очищення виконуються окремими командами.
- Для ручного вибору очистіть колишню чергу CancelWaitTarget, викличте Cast і клацніть потрібний об'єкт прицілом. Сам Cast чергу не очищає: сценарій міг підготувати її наперед.
- Для автоматичної мети спочатку викличте WaitTargetObject(serial/аліас), потім Cast(name). Такий порядок дозволяє відповісти на швидкий сервер сервера. Для заклинань без прицілу відповіді не готуйте.
- Сервер визначає доступність заклинання, ресурси, допустиму мету, дальність та ефект. Позитивний результат підтверджує лише локальне прийняття запиту.
- Підготовлена черга може залишитися у разі відмови сервера без прицілу. Видаліть її після обмеженого очікування або локальної відмови CancelWaitTarget. Не запускайте паралельно інші сценарії із target.
- Отриманий запит оновлює TicksSpell. Cast не чекає на анімацію, лікування або зміну HP. Каталожний ID пояснює внутрішній протокол, але не замінює назву аргументу.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. Cast

Відкидає числове позначення замість назви та викликає CastCore.

Повертає 1/0; Параметри target не зареєстровані.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Cast`.

#### 2. ConvertSpellName

Дозволяє ім'я/аліас за книгами клієнта та вбудованим словником.

Внутрішній ID використовується для відправки.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSpellName`.

#### 3. CastCore

Викликає bridge.Cast та оновлює TicksSpell під час прийняття.

Черга мети не змінює.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastCore`.

#### 4. Cast

Перевіряє ID, з'єднання та смерть, передає CastSpell на ігровий потік.

Прийняття запиту не підтверджує ефекту.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Cast`.

CastAtObject нижче — повністю наведена функція користувача. Вона має власні параметри, а UO.Cast всередині отримує тільки одну назву.


## Приклади

### Cure: вибрати мету мишкою

```vb
SUB Main()
    # Cure - єдиний аргумент Cast. Після запуску оберіть персонажа ігровим прицілом. Серверну відмову та результат перевіряйте у грі.
    UO.CancelWaitTarget()
    IF UO.Cast("Cure") THEN
        UO.Print("Choose the character with the spell cursor")
    ELSE
        UO.Print("Cure request rejected")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Cure - єдиний аргумент Cast. Після запуску оберіть персонажа ігровим прицілом. Серверну відмову та результат перевіряйте у грі.

### Heal: окрема мета на себе

```vb
SUB Main()
    UO.CancelWaitTarget()
    TRY
        # Ціль задається іншою командою до запиту каста.
        UO.WaitTargetObject("self")
        IF UO.Cast("Heal") THEN
            WAIT(3000)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Пояснення параметрів і виконання:**

- self - аргумент WaitTargetObject; Heal - єдиний аргумент Cast. 3000 – три секунди для прицілу у цьому прикладі, не гарантія завершення лікування. Finally видаляє відповідь, що залишилася, і при відмові.

### Повна функція для обраного союзника

```vb
SUB Main()
    # Спочатку оберіть персонажа, якого збираєтеся лікувати.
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

**Пояснення параметрів і виконання:**

- spellName, target, cleanupDelayMs — параметри функції CastAtObject, не перевантаження UO.Cast. Усередині Cast приймає лише spellName. ASC переводить рядковий ID до числа; 4000 – затримка очищення черги. TRUE означає прийняття запиту без успіху лікування.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-Cast) · [en](API-UO-Cast-en) · [uk](API-UO-Cast-uk) · [de](API-UO-Cast-de) · [fr](API-UO-Cast-fr) · [it](API-UO-Cast-it) · [es](API-UO-Cast-es) · [zh-tw](API-UO-Cast-zh-tw) · [ja](API-UO-Cast-ja) · [ko](API-UO-Cast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
