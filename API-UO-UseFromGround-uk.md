# UO.UseFromGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Шукає об'єкт заданого graphic на землі/у світі та відразу викликає його застосування. Зазвичай використовується для предметів, що лежать поруч, наприклад для відкриття рюкзака. Важлива особливість цього runtime: пошук заснований на FindType та може знайти також mobile з таким body; це не строго item-only вибірка. Для предметів із явним радіусом та вибором найближчого використовуйте UseType(..., ground, ...).

## Точний синтаксис

```text
UO.UseFromGround(type:Any) -> Integer
UO.UseFromGround(type:Any, color:Any) -> Integer
```

## Параметри

- `type` — Обов'язковий graphic. Наприклад, 0x0E75 — рюкзак. Число або числове hex-рядок; негативне число/0xFFFF - будь-який graphic. Значення тіла, наприклад 0x0190 (чоловік) та 0x0191 (жінка), можуть вибрати mobile; не підставляйте їх замість предмета type. Одночасно два типи цією формою не передаються.
- `color` — Необов'язковий hue, за замовчуванням -1 (будь-який). Негативне число/0xFFFF - будь-який, 0 - тільки hue 0. Інших параметрів немає: container, distance, nearest та maxZ до цієї команди не додають.

## Повертає

Integer - serial першого знайденого об'єкта, переданого UseObject, або 0. Це не кількість об'єктів, не graphic і не TRUE/FALSE. Об'єкт можна знайти, але сервер може заборонити застосування. Перевіряйте id <> 0 та окремо очікуваний ігровий ефект.

## Поведінка

- Використовує поточні FindDistance та FindVertical, враховує Ignore. Контейнер пошуку фіксований як ground, вкладений вміст не обходиться. Mobiles виключають self; по життю/видимості/notoriety окремого обмеження немає.
- Оновлює FindItem/FindCount/GetFoundItems всіма збігами пошуку, але застосовує лише перший результат. Найближчий не гарантований; предмети світу перевіряються раніше за mobiles.
- Не підбирає предмет у рюкзак, не переміщає персонажа, не чекає на відповідь сервера або закінчення target. За відсутності збігу друкує повідомлення. Для пошуку без дії використовуйте [UO.FindType](API-UO-FindType-uk).

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. UseFromGround

Передає type, color, ground=1, default range та recursive=false у bridge.FindType.

Для ненульового serial викликає UseObject та повертає цей serial.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseFromGround`.

#### 2. FindType

Скидає Find*, обходить предмети світу, потім mobiles з тим самим фільтром.

Реєструє всі збіги та повертає перший ID.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

Наступні помічники тимчасово змінюють налаштування пошуку та відновлюють їх у Finally.


## Приклади

### Відкрити лежачий рюкзак стандартного типу

```vb
# Відкрити лежачий рюкзак стандартного типу
#
# Шукає об'єкт заданого graphic на землі/у світі та відразу викликає його застосування. Зазвичай
# використовується для предметів, що лежать поруч, наприклад для відкриття рюкзака. Важлива особливість
# цього runtime: пошук заснований на FindType і може знайти також mobile з таким body; це не
# строго item-only вибірка. Для предметів із явним радіусом та вибором найближчого використовуйте
# UseType(..., ground, ...).
#
# Integer - serial першого знайденого об'єкта, переданого UseObject, або 0. Це не число
# об'єктів, не graphic і не TRUE/FALSE. Об'єкт можна знайти, але сервер може заборонити
# застосування. Перевіряйте id <> 0 та окремо очікуваний ігровий ефект.

SUB Main()
    # Тільки type; будь-який hue. Використовуються поточні FindDistance/FindVertical. bag - ID першого
    # результату, а чи не обов'язково найближчого. Вміст відкриється, лише якщо сервер дозволить.

    VAR bag = UO.UseFromGround(0x0E75)
    IF bag <> 0 THEN
        UO.AddObject("ground_bag", bag)
    ELSE
        UO.Print("No loaded ground backpack matches the search settings")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Тільки type; будь-який hue. Використовуються поточні FindDistance/FindVertical. bag - ID першого результату, а не обов'язково найближчого. Вміст відкриється, лише якщо сервер дозволить.

### Застосувати рюкзак потрібного фарбування поряд на тій самій висоті

```vb
SUB Main()
    VAR oldDistance = UO.FindDistance()
    VAR oldZ = UO.FindVertical()
    TRY
        UO.FindDistance(2)
        UO.FindVertical(0)
        # 0x0044 - конкретний hue, а не кількість і не відстань.
        VAR bag = UO.UseFromGround(0x0E75, 0x0044)
        IF bag <> 0 THEN
            UO.AddObject("colored_ground_bag", bag)
        END IF
    FINALLY
        UO.FindDistance(oldDistance)
        UO.FindVertical(oldZ)
    END TRY
END SUB
```

**Пояснення параметрів і виконання:**

- Пошук обмежений двома клітинами та однаковою Z. Колір 0x0044 дано для прикладу: замініть hue своєї речі. Параметри відновлюються навіть при помилці.

### Повна функція з явним радіусом пошуку

```vb
FUNCTION OpenGroundBagWithin(radius)
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(radius)
        RETURN UO.UseFromGround(0x0E75, -1)
    FINALLY
        UO.FindDistance(previous)
    END TRY
END FUNCTION

SUB Main()
    VAR selected = OpenGroundBagWithin(2)
    IF selected <> 0 THEN
        # Прибрати саме вікно цього рюкзака після перегляду не інший контейнер.
        WAIT(3000)
        UO.CloseClientUIWindow(3, selected)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- radius ставить FindDistance, а не третій аргумент UseFromGround. 3000 мс - час перегляду прикладу, що не підтвердження відкриття; тип вікна 3 - контейнер. У Find* залишаються результати цього пошуку.

---

[ru](API-UO-UseFromGround) · [en](API-UO-UseFromGround-en) · [uk](API-UO-UseFromGround-uk) · [de](API-UO-UseFromGround-de) · [fr](API-UO-UseFromGround-fr) · [it](API-UO-UseFromGround-it) · [es](API-UO-UseFromGround-es) · [zh-tw](API-UO-UseFromGround-zh-tw) · [ja](API-UO-UseFromGround-ja) · [ko](API-UO-UseFromGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
