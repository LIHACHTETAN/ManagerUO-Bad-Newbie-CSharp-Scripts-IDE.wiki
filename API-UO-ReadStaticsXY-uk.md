# UO.ReadStaticsXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає плоскі static запис поточної карти в клітці.

## Точний синтаксис

```text
UO.ReadStaticsXY(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Параметри

- `X` — Integer - світові координати клітини.
- `Y` — Integer - світові координати клітини.
- `WorldNum` — Integer номер поточної картки. Інша карта не підвантажується та дає порожній масив.

## Повертає

Array Integer, трійки [graphic, Z, hue, graphic, Z, hue, ...]. Відсутність картки / розбіжність WorldNum - порожній масив.

## Поведінка

- Bridge.GetStaticTiles включає Static, Multi і Item з TNext-ланцюжка клітини; Land виключено. Це не запис Pascal і не масив вкладених триелементних записів.
- Кількість записів = GetArrayLength(result)/3. Читаються лише завантажені дані; немає запитів невідомої геометрії серверу.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає плоскі static запис поточної карти в клітці.

Bridge.GetStaticTiles включає Static, Multi і Item з TNext-ланцюжка клітини; Land виключено. Це не запис Pascal і не масив вкладених триелементних записів.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Bridge.GetStaticTiles включає Static, Multi і Item з TNext-ланцюжка клітини; Land виключено. Це не запис Pascal і не масив вкладених триелементних записів.

Array Integer, трійки [graphic, Z, hue, graphic, Z, hue, ...]. Відсутність картки / розбіжність WorldNum - порожній масив.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetStaticTiles`.

Кількість записів = GetArrayLength(result)/3. Читаються лише завантажені дані; немає запитів невідомої геометрії серверу.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає плоскі static запис поточної карти в клітці.
#
# Array Integer, трійки [graphic, Z, hue, graphic, Z, hue, ...]. Відсутність картки/незбігу
# WorldNum - порожній масив.

Sub Main()
    # Читає плоскі static запис поточної карти в клітці.

    # Читає плоскі static запис поточної карти в клітці.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print(UO.GetArrayLength(records) / 3)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає плоскі static запис поточної карти в клітці.

### Явний варіант

```vb
# Явний варіант
#
# Читає плоскі static запис поточної карти в клітці.
#
# Array Integer, трійки [graphic, Z, hue, graphic, Z, hue, ...]. Відсутність картки/незбігу
# WorldNum - порожній масив.

Sub Main()
    # Bridge.GetStaticTiles включає Static, Multi і Item з TNext-ланцюжка клітини; Land виключено.
    # Це не запис Pascal і не масив вкладених триелементних записів.

    # Bridge.GetStaticTiles включає Static, Multi і Item з TNext-ланцюжка клітини; Land виключено. Це не запис Pascal і не масив вкладених триелементних записів.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    If UO.GetArrayLength(records) >= 3 Then
        UO.Print(records[0])
        UO.Print(records[1])
        UO.Print(records[2])
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge.GetStaticTiles включає Static, Multi і Item з TNext-ланцюжка клітини; Land виключено. Це не запис Pascal і не масив вкладених триелементних записів.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає плоскі static запис поточної карти в клітці.
#
# Array Integer, трійки [graphic, Z, hue, graphic, Z, hue, ...]. Відсутність картки/незбігу
# WorldNum - порожній масив.

Sub Main()
    # Кількість записів = GetArrayLength(result)/3. Читаються лише завантажені дані; ні
    # запитів невідомої геометрії серверу

    # Кількість записів = GetArrayLength(result)/3. Читаються лише завантажені дані; немає запитів невідомої геометрії серверу.
    Dim map = UO.WorldNum()
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map)
    Dim i = 0
    While i + 2 < UO.GetArrayLength(records)
        UO.Print(STR(records[i]) & " " & STR(records[i + 1]) & " " & STR(records[i + 2]))
        i = i + 3
    Wend
End Sub
```

**Пояснення параметрів і виконання:**

- Кількість записів = GetArrayLength(result)/3. Читаються лише завантажені дані; немає запитів невідомої геометрії серверу.

---

[ru](API-UO-ReadStaticsXY) · [en](API-UO-ReadStaticsXY-en) · [uk](API-UO-ReadStaticsXY-uk) · [de](API-UO-ReadStaticsXY-de) · [fr](API-UO-ReadStaticsXY-fr) · [it](API-UO-ReadStaticsXY-it) · [es](API-UO-ReadStaticsXY-es) · [zh-tw](API-UO-ReadStaticsXY-zh-tw) · [ja](API-UO-ReadStaticsXY-ja) · [ko](API-UO-ReadStaticsXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
