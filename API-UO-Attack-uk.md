# UO.Attack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Надсилає запит атаки на конкретний serial. Підходить, коли ціль вже обрана користувачем або знайдена іншою командою; самостійного пошуку по одягу/дистанції тут немає.

## Точний синтаксис

```text
UO.Attack(ObjID:Any) -> Unit
UO.Attack(id:Integer) -> Unit
UO.Attack(id:String) -> Unit
```

## Параметри

- `id` — Serial mobile: Integer, десятковий/hex-рядок або ім'я об'єкта (наприклад lasttarget або ім'я AddObject). Чи не graphic/type і не назва класу. Обов'язковий аргумент; 0 не є командою зупинки бою. Для вибору мети без її ID використовуйте пошук або ігровий target.
- `ObjID` — Serial mobile: Integer, десятковий/hex-рядок або ім'я об'єкта (наприклад lasttarget або ім'я AddObject). Чи не graphic/type і не назва класу. Обов'язковий аргумент; 0 не є командою зупинки бою. Для вибору мети без її ID використовуйте пошук або ігровий target.

## Повертає

Unit - значення немає. Пишіть UO.Attack(enemy) окремим рядком, не VAR result=UO.Attack(...). Завершення дзвінка не підтверджує попадання, шкоду або згоду сервера.

## Поведінка

- Сам собою виклик не відкидає мертвих, далеких, self, союзників, порожній serial або предмети. Перевіряйте обрану мету; краще відфільтрований mobile з GetMobiles/FindMan.
- Використовується штатний GameActions.Attack: можливе питання про кримінальну атаку при EnabledCriminalActionQuery. При звичайному ході оновлюються LastAttack/NewTargetSystemSerial і надсилається пакет запиту атаки.
- Команда не включає WarMode окремо, не виконує подвійний клік мишею, не прокладає маршрут, не запускає цикл повторних атак. Обробка бойового режиму та подальшого бою залежить від сервера.
- Для рядка невідомого об'єктного імені можлива помилка дозволу. Перевірка Exists доводить наявність об'єкта, але не те, що це mobile; GetMobiles видає саме mobiles.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. Attack

Рядкова форма дозволяє ім'я в serial; цифрова передає ID клієнту.

Значення, що повертається, немає.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Attack`.

#### 2. Attack

На ігровому потоці викликає GameActions.Attack.

Застосовуються штатне підтвердження кримінальної дії та надсилання запиту.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

Приціл користувача, сортування та підбір екіпірування не є частиною цієї команди.


## Приклади

### Атакувати останню обрану живу мету після перевірки

```vb
SUB Main()
    VAR selected = UO.LastTarget()
    # LastTarget returns an Integer, matching the IDs in the array below.
    # Шукаємо цей ID серед живих видимих mobiles, дозволених notoriety.
    VAR allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(allowed)
        IF allowed[i] = selected THEN
            UO.Attack(selected)
            RETURN
        END IF
        i += 1
    WEND
    UO.Print("Selected target does not pass the filters")
END SUB
```

**Пояснення параметрів і виконання:**

- lasttarget може бути предметом чи дружнім персонажем. Список allowed виключає ці випадки; Attack викликається максимум один раз.

### Спочатку знайти Enemy, потім атакувати при доступній висоті

```vb
SUB Main()
    # FindMan: статус = 5, радіус = 6, nearest = true, maxZ = 4, будь-який body/hue.
    VAR enemy = UO.FindMan(5, 6, true, 4, -1, -1, false)
    IF enemy = 0 THEN
        RETURN
    END IF
    IF UO.IsDead(enemy) = 0 THEN
        UO.AddObject("enemy", enemy)
        UO.Attack(enemy)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- FindMan повертає serial та не атакує. Перевірку IsDead додано окремо, тому що FindMan не має aliveOnly.

### Найближча мета з окремою перевіркою геометрії

```vb
SUB Main()
    VAR targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(targets)
        VAR enemy = targets[i]
        # Усі сім аргументів CheckLOS: звідки, куди, номер картки.
        IF UO.CheckLOS(UO.GetX(self), UO.GetY(self), UO.GetZ(self), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum()) THEN
            UO.Attack(enemy)
            RETURN
        END IF
        i += 1
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- GetMobiles вже упорядкований nearest=true. Якщо перед першою метою стіна, перевіряється така; наявність visibleOnly само по собі не замінює CheckLOS. Серверна перевірка може відрізнятись.

---

[ru](API-UO-Attack) · [en](API-UO-Attack-en) · [uk](API-UO-Attack-uk) · [de](API-UO-Attack-de) · [fr](API-UO-Attack-fr) · [it](API-UO-Attack-it) · [es](API-UO-Attack-es) · [zh-tw](API-UO-Attack-zh-tw) · [ja](API-UO-Attack-ja) · [ko](API-UO-Attack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
