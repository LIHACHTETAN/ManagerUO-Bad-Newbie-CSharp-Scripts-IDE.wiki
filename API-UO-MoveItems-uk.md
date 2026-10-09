# UO.MoveItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Перекладає всі відповідні предмети безпосередньо з одного контейнера в інший або землю. Предмети вибираються за graphic та hue; кожен стос переноситься цілком. Це перенесення речей, а не ходьба персонажа та не інтерактивне включення MassMove.

## Точний синтаксис

```text
UO.MoveItems(Container:Any, ItemsType:Any, ItemsColor:Any, MoveIntoID:Any, X:Any, Y:Any, Z:Any, DelayMS:Any) -> Any
```

## Параметри

- `Container` — Serial вихідного контейнера, наприклад backpack, "backpack", ім'я AddObject або hex-ID. Вміст має бути вже завантажений. 0 не є допустимим джерелом; ground не вибирає речі навколо персонажа. Для рюкзака вказуйте backpack, а не self.
- `ItemsType` — Graphic предмета, наприклад, 0x0EED — золото. Чи не ID речі і не тіло mobile. Негативне чи 0xFFFF — всі типи. Масив/маска типів не приймається.
- `ItemsColor` — Hue речі. -1 (або інше від'ємне число) та 0xFFFF - будь-який; 0 – тільки hue 0. Чи не serial і не notoriety.
- `MoveIntoID` — Serial контейнер призначення або об'єктний аліас. Для свого рюкзака - backpack. Для землі - число 0 (також ground/"ground"/UO.Ground()). Джерело та призначення повинні відрізнятися. -1 не є скороченням backpack у цій команді. Self - serial mobile, а не автоматична підстановка його рюкзака.
- `X` — При ненульовому контейнері - позиція ВСЕРЕДИНІ його гампа; -1,-1 залишають розміщення серверу. При землі - світові координати 0..65535, обидві обов'язкові та невід'ємні. Чи не екранні пікселі ігрового світу і не кінцева точка маршруту.
- `Y` — При ненульовому контейнері - позиція ВСЕРЕДИНІ його гампа; -1,-1 залишають розміщення серверу. При землі - світові координати 0..65535, обидві обов'язкові та невід'ємні. Чи не екранні пікселі ігрового світу і не кінцева точка маршруту.
- `Z` — Висота світу під час викладання землі; використовуйте реальну висоту місця (протокольний діапазон -128..127). У контейнерному прикладі вказують 0. Це не індекс шару екіпірування.
- `DelayMS` — Затримка між прийнятими запитами мілісекундах. Реально застосовується max(GrabDelay, max(0, DelayMS)); очікування є також після останнього відправленого перенесення. 350 не означає предметів 350 і не гарантує підтвердження за 350 мс.

## Повертає

Реєстрація Any фактично повертає Integer 1/TRUE, якщо прийнято хоча б один запит перенесення, інакше 0/FALSE. Це не кількість предметів і не гарантія перенесення всіх збігів. Перевірте вміст після відповіді сервера. Аварійне скасування перериває процедуру і має повертати FALSE.

## Поведінка

- Усі вісім аргументів обов'язкові. Одноразово створюється перелік прямих дочірніх предметів вихідного контейнера; рекурсивного обходу немає. Вкладений мішок, що потрапив до списку, переміщається як один предмет разом із вмістом, а не розпаковується.
- Бере весь поточний стос кожного збігу. Межа кількості предметів чи одиниць цією командою не задається; для таких сценаріїв дивіться [UO.MassMove](API-UO-MassMove-uk). Ignore не використовується як додатковий фільтр для цієї вибірки.
- Перед кожною дією повторно перевіряє, що предмет у вихідному контейнері. Заборона вкласти контейнер у себе/нащадок та недоступність предмета можуть призвести до пропуску. Черга не є транзакцією: вже надіслані дії не відкочуються.
- При source=0, однакових source/destination або землі з негативними X/Y повертає 0 та повідомляє помилку. Сервер визначає дозвіл, дальність, місткість та остаточний результат. Не виконуйте одночасно інші операції з піднятими речами.

### Внутрішні функції: послідовність виконання

Нижче описана реалізація цього двигуна. Імена внутрішніх методів є додатковими командами BASIC.

#### 1. ExecuteClientApiCompatibility

У гілці MoveItems перетворює вісім аргументів і викликає bridge.MoveItems.

Сам скрипт не будує маршрут і не крокує.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. MoveContainerItems

Вибирає прямий вміст type/hue; для кожного доступного предмета запитує перенесення та витримує затримку.

Вважає обрані та відправлені предмети; назовні MoveItems повертає тільки Sent > 0 як 1/0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveContainerItems`.

#### 3. TryMoveItemRequest

Перевіряє предмет/призначення, піднімає стопку і відправляє DropItem.

Координати залежать від того, заданий контейнер serial або ground=0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TryMoveItemRequest`.

Приклади задають існуючі контейнери та явні координати; остаточний вміст підтверджується серверними оновленнями.


## Приклади

### Зібрати золото з вибраної скрині в рюкзак

```vb
SUB Main()
    # Заздалегідь відкрийте вихідну скриню та виберіть її target.
    VAR source = ASC(UO.GetSerial("lasttarget"), 0)
    IF source = 0 OrElse source = backpack OrElse NOT UO.Exists(source) THEN
        RETURN
    END IF
    # source, gold type, any hue, backpack, auto X/Y, Z, delay ms.
    VAR sent = UO.MoveItems(source, 0x0EED, -1, backpack, -1, -1, 0, 350)
    IF sent = FALSE THEN
        UO.Print("No gold transfer request was accepted")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x0EED - type золота; -1 в ItemsColor - будь-який hue. -1,-1 після backpack - автоматичне положення в гампі, а не земля. 350 мс - мінімальна бажана затримка, з урахуванням GrabDelay. Усі прямі стоси золота беруться цілком.

### Покласти бинти в задане місце гампа скрині

```vb
SUB Main()
    # Відкрийте скриню призначення та виберіть її target перед запуском.
    VAR destination = ASC(UO.GetSerial("lasttarget"), 0)
    IF destination = 0 OrElse destination = backpack OrElse NOT UO.Exists(destination) THEN
        RETURN
    END IF
    # 30,40 — координати ВСЕРЕДИНІ вікна destination.
    VAR sent = UO.MoveItems(backpack, 0x0E21, -1, destination, 30, 40, 0, 350)
    IF sent <> 0 THEN
        UO.Print("Transfer requested; verify the destination contents")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 0x0E21 - бинти, не тіло людини. backpack - джерело, destination - serial скрині. Усі збіги скеровуються в одну точку 30,40; сервер може об'єднати стоси або скоригувати положення.

### Викласти всі прямі стоси вибраного type поряд на землю

```vb
FUNCTION DropTypeBesideMe(itemType)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    # 0 - земля. X/Y/Z - координати світу, а не гампа.
    RETURN UO.MoveItems(backpack, itemType, -1, 0, x, y, z, 350)
END FUNCTION

SUB Main()
    # Приклад викладає золото. Перед запуском перевірте вільну клітинку X+1/Y.
    IF NOT DropTypeBesideMe(0x0EED) THEN
        UO.Print("No ground drop request was accepted")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- itemType задає тип, не кількість; переносяться всі його прямі стоси в рюкзаку. X+1/Y/Z — приклад сусідньої точки на одній висоті: при схилі/стіні виберіть правильну координату. Призначення 0 є обов'язковим для світового режиму. TRUE говорить лише про прийнятий запит, не про звільнений рюкзак.

---

[ru](API-UO-MoveItems) · [en](API-UO-MoveItems-en) · [uk](API-UO-MoveItems-uk) · [de](API-UO-MoveItems-de) · [fr](API-UO-MoveItems-fr) · [it](API-UO-MoveItems-it) · [es](API-UO-MoveItems-es) · [zh-tw](API-UO-MoveItems-zh-tw) · [ja](API-UO-MoveItems-ja) · [ko](API-UO-MoveItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
