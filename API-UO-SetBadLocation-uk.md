# UO.SetBadLocation

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Додає X/Y до списку заборонених клітин для наступних маршрутів MoveXY, NewMoveXY, MoveXYZ, PMove та запитів GetPathArray/GetPathArray3D.

## Точний синтаксис

```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

## Параметри

- `X` — Світовий X клітини, що виключається.
- `Y` — Світовий Y клітини, що виключається.

## Повертає

Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число кроків.

## Поведінка

- Ключ складається з X/Y, без карти та Z. Координати мають бути цілими в межах 0..65535; Вихід за діапазон викликає помилку скрипта.
- Заборони відносяться до runtime скрипта. Новий маршрут або запит отримує їхній знімок. Вже маршрут, що йде, зберігає свій знімок, включаючи внутрішній перерахунок. Після зміни списку запустіть новий маршрут.
- Це не зміна карти: звичайний ручний рух та маршрути іншого runtime не отримують цю заборону. Вихідну клітину можна залишити, навіть якщо вона відзначена забороненою.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Додає X/Y до списку заборонених клітин для наступних маршрутів MoveXY, NewMoveXY, MoveXYZ, PMove та запитів GetPathArray/GetPathArray3D.

Зареєстровані форми:
```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

Ключ складається з X/Y, без карти та Z. Координати мають бути цілими в межах 0..65535; Вихід за діапазон викликає помилку скрипта.

Перевірений фрагмент C#:
```csharp
case "setbadlocation":
                {
                    int x = Arg(0), y = Arg(1);
                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");
                    state.BadLocations.Add(x + "," + y);
                    return InjectionValue.Unit;
                }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число кроків.


## Приклади

### Виключити сусідню клітину із розрахунку

```vb
# Виключити сусідню клітину із розрахунку
#
# Додає X/Y до списку заборонених клітин для наступних маршрутів MoveXY, NewMoveXY, MoveXYZ,
# PMove та запитів GetPathArray/GetPathArray3D.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число
# кроків.

SUB Main()
    # X/Y — клітина на схід від персонажа.
    # Якщо можливий обхід, повертається інший шлях; персонаж не рухається.

    UO.SetBadLocation(UO.GetX() + 1, UO.GetY())
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Пояснення параметрів і виконання:**

- X/Y — клітина на схід від персонажа.
- Якщо можливий обхід, повертається інший шлях; персонаж не рухається.

### Додати дві клітинки

```vb
# Додати дві клітинки
#
# Додає X/Y до списку заборонених клітин для наступних маршрутів MoveXY, NewMoveXY, MoveXYZ,
# PMove та запитів GetPathArray/GetPathArray3D.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число
# кроків.

SUB Main()
    # Кожен дзвінок додає одну пару X/Y.
    # Повторення пари не створює другої окремої заборони; Z не є параметром.

    UO.SetBadLocation(1445, 1690)
    UO.SetBadLocation(1445, 1691)
END SUB
```

**Пояснення параметрів і виконання:**

- Кожен дзвінок додає одну пару X/Y.
- Повторення пари не створює другої окремої заборони; Z не є параметром.

### Очистити прикладні заборони перед новим маршрутом

```vb
# Очистити прикладні заборони перед новим маршрутом
#
# Додає X/Y до списку заборонених клітин для наступних маршрутів MoveXY, NewMoveXY, MoveXYZ,
# PMove та запитів GetPathArray/GetPathArray3D.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; це не true/false і не число
# кроків.

SUB Main()
    # ClearBadLocationList видаляє всі збережені пари.
    # Природні перешкоди картки все одно враховуються.

    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Пояснення параметрів і виконання:**

- ClearBadLocationList видаляє всі збережені пари.
- Природні перешкоди картки все одно враховуються.

---

[ru](API-UO-SetBadLocation) · [en](API-UO-SetBadLocation-en) · [uk](API-UO-SetBadLocation-uk) · [de](API-UO-SetBadLocation-de) · [fr](API-UO-SetBadLocation-fr) · [it](API-UO-SetBadLocation-it) · [es](API-UO-SetBadLocation-es) · [zh-tw](API-UO-SetBadLocation-zh-tw) · [ja](API-UO-SetBadLocation-ja) · [ko](API-UO-SetBadLocation-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
