# UO.SetBadObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Виключає з наступних маршрутів та запитів шляхи клітини навколо завантажених предметів світу, вибраних graphic та hue.

## Точний синтаксис

```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

## Параметри

- `ObjType` — Graphic/type об'єкта, 0..65535. 0xFFFF або -1 дозволяє будь-який тип. Це не serial конкретного екземпляра.
- `Color` — Hue предмета, 0..65535. 0xFFFF або -1 дозволяє будь-який колір; 0 означає саме hue 0.
- `Radius` — Радіус у клітинах, 0..255 включно. 0 виключає клітину предмета. R виключає квадрат max(abs(dx),abs(dy)) <= R навколо нього, включаючи діагональні клітини.

## Повертає

Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число кроків.

## Поведінка

- Параметри є обов'язковими. Невідповідний діапазон викликає помилку скрипта, а не мовчазне усічення числа.
- Правила накопичуються у поточному runtime. Збіглися правила об'єднуються: для одного предмета застосовується найбільший радіус. ClearBadObjectList видаляє ці правила.
- Враховуються завантажені динамічні предмети з Container=0, включаючи доступні для клієнта двері. Предмети всередині контейнерів, NPC та статика картки цим фільтром не вибираються. Для персонажів використовуйте avoidMobiles, для окремих клітин SetBadLocation.
- На початку MoveXY/NewMoveXY/MoveXYZ/PMove або GetPathArray/GetPathArray3D створюється знімок правил і положень предметів. Подальші зміни світу та списку не змінюють цей знімок; новий запуск отримує нові дані.
- Фільтр не надсилає нічого серверу, не змушує закритий контейнер завантажити вміст та не змінює ручний рух. Правила X/Y не мають окремого обмеження щодо Z.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Виключає з наступних маршрутів та запитів шляхи клітини навколо завантажених предметів світу, вибраних graphic та hue.

Зареєстровані форми:
```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

Параметри є обов'язковими. Невідповідний діапазон викликає помилку скрипта, а не мовчазне усічення числа.

Перевірений фрагмент C#:
```csharp
case "setbadobject":
                {
                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);
                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");
                    state.BadObjects.Add(type + "," + hue + "," + radius);
                    return InjectionValue.Unit;
                }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. ResolveType

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Правила накопичуються у поточному runtime. Збіглися правила об'єднуються: для одного предмета застосовується найбільший радіус. ClearBadObjectList видаляє ці правила.

Перевірений фрагмент C#:
```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ResolveType`.

#### 3. ResolveType

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Враховуються завантажені динамічні предмети з Container=0, включаючи доступні для клієнта двері. Предмети всередині контейнерів, NPC та статика картки цим фільтром не вибираються. Для персонажів використовуйте avoidMobiles, для окремих клітин – SetBadLocation.

Перевірений фрагмент C#:
```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ResolveType`.

#### 4. ResolveType

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

На початку MoveXY/NewMoveXY/MoveXYZ/PMove або GetPathArray/GetPathArray3D створюється знімок правил і положень предметів. Подальші зміни світу та списку не змінюють цей знімок; новий запуск отримує нові дані.

Перевірений фрагмент C#:
```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ResolveType`.

#### 5. IsTargeting

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Фільтр не надсилає нічого серверу, не змушує закритий контейнер завантажити вміст та не змінює ручний рух. Правила X/Y не мають окремого обмеження щодо Z.

Перевірений фрагмент C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `IsTargeting`.

#### 6. GetWaitTargetQueue

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Фільтр не надсилає нічого серверу, не змушує закритий контейнер завантажити вміст та не змінює ручний рух. Правила X/Y не мають окремого обмеження щодо Z.

Перевірений фрагмент C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetWaitTargetQueue`.

#### 7. CancelTarget

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Фільтр не надсилає нічого серверу, не змушує закритий контейнер завантажити вміст та не змінює ручний рух. Правила X/Y не мають окремого обмеження щодо Z.

Перевірений фрагмент C#:
```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CancelTarget`.

Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число кроків.


## Приклади

### Обійти предмети певного типу

```vb
# Обійти предмети певного типу
#
# Виключає з наступних маршрутів та запитів шляхи клітини навколо завантажених предметів світу,
# вибраних за graphic та hue.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число
# кроків.

SUB Main()
    # ObjType=0x398C — приклад graphic: замініть типом перешкоди на сервері. Color=0xFFFF
    # вибирає будь-який колір; Radius=1 виключає квадрат 3×3 навколо кожного відповідного предмета.
    # NewMoveXY йде на п'ять клітин на схід, з точними X/Y, пішки, без callback і з timeout=5000
    # мс. ok=1 означає досягнення мети; 0 не підтверджує обхід.

    UO.SetBadObject(0x398C, 0xFFFF, 1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 0, 5000)
    UO.Print(STR(ok))
END SUB
```

**Пояснення параметрів і виконання:**

- ObjType=0x398C — приклад graphic: замініть типом перешкоди на сервері. Color=0xFFFF вибирає будь-який колір; Radius=1 виключає квадрат 3×3 навколо кожного відповідного предмета.
- NewMoveXY йде на п'ять клітин на схід, з точними X/Y, пішки, без callback і з timeout=5000 мс. ok=1 означає досягнення мети; 0 не підтверджує обхід.

### Перевірити шлях з точним кольором без руху

```vb
# Перевірити шлях з точним кольором без руху
#
# Виключає з наступних маршрутів та запитів шляхи клітини навколо завантажених предметів світу,
# вибраних за graphic та hue.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число
# кроків.

SUB Main()
    # Color=0x0044 вибирає тільки цей hue, а Radius=0 виключає лише зайняту предметом клітину.
    # ClearBadObjectList видаляє колишні правила типу та кольору.
    # GetPathArray повертає записи [x,y,z], включаючи вихідну точку. Порожній масив означає
    # відсутність повного шляху за поточних обмежень. Персонаж залишається дома.

    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, 0x0044, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    UO.Print("Path records: " + STR(GetArrayLength(path)))
END SUB
```

**Пояснення параметрів і виконання:**

- Color=0x0044 вибирає тільки цей hue, а Radius=0 виключає лише зайняту предметом клітину. ClearBadObjectList видаляє колишні правила типу та кольору.
- GetPathArray повертає записи [x,y,z], включаючи вихідну точку. Порожній масив означає відсутність повного шляху за поточних обмежень. Персонаж залишається дома.

### Тимчасово виключити клітини будь-яких предметів світу

```vb
# Тимчасово виключити клітини будь-яких предметів світу
#
# Виключає з наступних маршрутів та запитів шляхи клітини навколо завантажених предметів світу,
# вибраних за graphic та hue.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число
# кроків.

SUB Main()
    # ObjType=-1 і Color=-1 - обидва wildcard. Radius=0 виключає клітини всіх завантажених предметів
    # світу, але не NPC і не вміст сумок.
    # Очищення діє на майбутні запити. Вже отриманий path зберігається; це масив координат, а
    # не активний маршрут.

    UO.SetBadObject(-1, -1, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.ClearBadObjectList()
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Пояснення параметрів і виконання:**

- ObjType=-1 і Color=-1 - обидва wildcard. Radius=0 виключає клітини всіх завантажених предметів світу, але не NPC і вміст сумок.
- Очищення діє на майбутні запити. Вже отриманий path зберігається; це масив координат, а чи не активний маршрут.

---

[ru](API-UO-SetBadObject) · [en](API-UO-SetBadObject-en) · [uk](API-UO-SetBadObject-uk) · [de](API-UO-SetBadObject-de) · [fr](API-UO-SetBadObject-fr) · [it](API-UO-SetBadObject-it) · [es](API-UO-SetBadObject-es) · [zh-tw](API-UO-SetBadObject-zh-tw) · [ja](API-UO-SetBadObject-ja) · [ko](API-UO-SetBadObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
