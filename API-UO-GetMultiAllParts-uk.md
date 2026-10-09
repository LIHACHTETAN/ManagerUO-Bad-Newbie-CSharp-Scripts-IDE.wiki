# UO.GetMultiAllParts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає запис компонент одного будинку.

## Точний синтаксис

```text
UO.GetMultiAllParts(MultiID:Any) -> Any
```

## Параметри

- `MultiID` — Serial/ID конкретного об'єкта: Integer, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type. Має бути ID завантаженого будинку в HouseManager.

## Повертає

Array<Array<Integer>>. Кожен рядок містить 9 полів: [0] graphic/type компоненти, [1] hue, [2] світовий X, [3] світовий Y, [4] світовий Z, [5] multiOffsetX - Зміщення X від multi, [6] multiOffsetY - Зміщення Y, [7] multiOffsetZ - Зміщення Z, [8] multiSerial — serial вдома. Немає компонент - порожній Array. Graphic не є ID; в окремих статичних компонентів тут немає власного serial.

## Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у VAR, перевіряйте GetArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Повертаються відомі, не видалені компоненти HouseManager. Окрема статика карти та land до цього списку не входять. Рядки є знімком; фіксований порядок або сортування за Z не обіцяються.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. ExecuteClientApiCompatibility

Читає запис компонент одного будинку. У цій стадії викликаються `GetMultiAllParts`. Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера. Array – масив з індексами від 0. Зберігайте його у VAR, перевіряйте GetArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial). Повертаються відомі, не видалені компоненти HouseManager. Окрема статика карти та land до цього списку не входять. Рядки є знімком; фіксований порядок або сортування за Z не обіцяються.

```csharp
case "getmultiallparts":
                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetMultiAllParts

Метод `GetMultiAllParts` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int[][] GetMultiAllParts(int multiId) => Invoke(() =>
        {
            if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house))
                return Array.Empty<int[]>();

            return house.Components
                .Where(component => component != null && !component.IsDestroyed)
                .Select(component => new[]
                {
                    (int)component.Graphic,
                    (int)component.Hue,
                    (int)component.X,
                    (int)component.Y,
                    (int)component.Z,
                    component.MultiOffsetX,
                    component.MultiOffsetY,
                    component.MultiOffsetZ,
                    multiId
                })
                .ToArray();
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetMultiAllParts`.

Підсумок зовнішньої команди: Array<Array<Integer>>. Кожен рядок містить 9 полів: [0] graphic/type компоненти, [1] hue, [2] світовий X, [3] світовий Y, [4] світовий Z, [5] multiOffsetX - Зміщення X від multi, [6] multiOffsetY - Зміщення Y, [7] multiOffsetZ - Зміщення Z, [8] multiSerial — serial вдома. Немає компонент - порожній Array. Graphic не є ID; в окремих статичних компонентів тут немає власного serial.


## Приклади

### Порахувати компоненти

```vb
# Порахувати компоненти
#
# Читає запис компонент одного будинку.
#
# Array<Array<Integer>>. Кожен рядок містить 9 полів: [0] graphic/type компоненти, [1] hue, [2]
# світовий X, [3] світовий Y, [4] світовий Z, [5] multiOffsetX - Зміщення X від multi, [6]
# multiOffsetY - Зміщення Y, [7] multiOffsetZ - Зміщення Z, [8] multiSerial — serial вдома.
# Немає компонент - порожній Array. Graphic не є ID; в окремих статичних компонентів тут немає
# власного serial.

SUB Main()
    # Спочатку вибирається завантажений будинок.
    # Довжина - число компонентів, не їх висота і не число будинків.

    # Спочатку вибирається завантажений будинок.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**Пояснення параметрів і виконання:**

- Спочатку вибирається завантажений будинок.
- Довжина - число компонентів, не їх висота і не число будинків.

### Прочитати graphic та положення першої компоненти

```vb
# Прочитати graphic та положення першої компоненти
#
# Читає запис компонент одного будинку.
#
# Array<Array<Integer>>. Кожен рядок містить 9 полів: [0] graphic/type компоненти, [1] hue, [2]
# світовий X, [3] світовий Y, [4] світовий Z, [5] multiOffsetX - Зміщення X від multi, [6]
# multiOffsetY - Зміщення Y, [7] multiOffsetZ - Зміщення Z, [8] multiSerial — serial вдома.
# Немає компонент - порожній Array. Graphic не є ID; в окремих статичних компонентів тут немає
# власного serial.

SUB Main()
    # parts[0] - перший рядок масиву. Її [0] - type, [2]/[3]/[4] - світові X/Y/Z.
    # Індекси [5]/[6]/[7] натомість містять відносні зміщення.

    # parts[0] - перший рядок масиву. Її [0] - type, [2]/[3]/[4] - світові X/Y/Z.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    IF GetArrayLength(parts) > 0 THEN
        VAR part = parts[0]
        UO.Print('Type: 0x' + Hex(part[0]))
        UO.Print(STR(part[2]) + ',' + STR(part[3]) + ',' + STR(part[4]))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- parts[0] - перший рядок масиву. Її [0] - type, [2]/[3]/[4] - світові X/Y/Z.
- Індекси [5]/[6]/[7] натомість містять відносні зміщення.

### Обійти компоненти та вивести власників

```vb
# Обійти компоненти та вивести власників
#
# Читає запис компонент одного будинку.
#
# Array<Array<Integer>>. Кожен рядок містить 9 полів: [0] graphic/type компоненти, [1] hue, [2]
# світовий X, [3] світовий Y, [4] світовий Z, [5] multiOffsetX - Зміщення X від multi, [6]
# multiOffsetY - Зміщення Y, [7] multiOffsetZ - Зміщення Z, [8] multiSerial — serial вдома.
# Немає компонент - порожній Array. Graphic не є ID; в окремих статичних компонентів тут немає
# власного serial.

SUB Main()
    # [8] - serial вдома, [7] - усунення Z компоненти.
    # Не передавайте part[0] у команду, яка чекає на serial вдома: це graphic окремої компоненти.

    # [8] - serial вдома, [7] - усунення Z компоненти.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    VAR i = 0
    WHILE i < GetArrayLength(parts)
        VAR part = parts[i]
        UO.Print('Multi: 0x' + Hex(part[8]) + ', offset Z: ' + STR(part[7]))
        i = i + 1
    WEND
END SUB
```

**Пояснення параметрів і виконання:**

- [8] - serial вдома, [7] - усунення Z компоненти.
- Не передавайте part[0] у команду, яка чекає на serial вдома: це graphic окремої компоненти.

---

[ru](API-UO-GetMultiAllParts) · [en](API-UO-GetMultiAllParts-en) · [uk](API-UO-GetMultiAllParts-uk) · [de](API-UO-GetMultiAllParts-de) · [fr](API-UO-GetMultiAllParts-fr) · [it](API-UO-GetMultiAllParts-it) · [es](API-UO-GetMultiAllParts-es) · [zh-tw](API-UO-GetMultiAllParts-zh-tw) · [ja](API-UO-GetMultiAllParts-ja) · [ko](API-UO-GetMultiAllParts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
