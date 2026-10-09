# UO.PrivateGetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Шукає перший graphic у заданому діапазоні у локальній клітині.

## Точний синтаксис

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```

## Параметри

- `x` — Integer - світові координати поточної карти.
- `y` — Integer - світові координати поточної карти.
- `unknown` — Legacy-параметр Integer зберігається в синтаксисі, але bridge його не використовує.
- `minTile` — Integer включні межі graphic. Порядок не змінюється автоматично; minTile>maxTile не дає збігу.
- `maxTile` — Integer включні межі graphic. Порядок не змінюється автоматично; minTile>maxTile не дає збігу.

## Повертає

String "0xXXXX" першого відповідного graphic; "0x0000" — немає збігу або картка не завантажена. Цей graphic=0 також має це уявлення.

## Поведінка

- PrivateGetTile обходить TNext-ланцюжок всіх об'єктів клітини в порядку карти і порівнює graphic>=minTile && graphic<=maxTile. Не фільтрує тільки Static і не враховує hue/висота.
- Немає Pathfinder/серверний запит. Для точної структурованої геометрії використовуйте GetWorldCell/ReadStaticsXY. Guard відсутньої карти повертає колишній no-match sentinel.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. PrivateGetTile

Шукає перший graphic у заданому діапазоні у локальній клітині.

PrivateGetTile обходить TNext-ланцюжок всіх об'єктів клітини в порядку карти і порівнює graphic>=minTile && graphic<=maxTile. Не фільтрує тільки Static і не враховує hue/висота.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `PrivateGetTile`.

#### 2. PrivateGetTile

PrivateGetTile обходить TNext-ланцюжок всіх об'єктів клітини в порядку карти і порівнює graphic>=minTile && graphic<=maxTile. Не фільтрує тільки Static і не враховує hue/висота.

String "0xXXXX" першого відповідного graphic; "0x0000" — немає збігу або картка не завантажена. Цей graphic=0 також має це уявлення.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `PrivateGetTile`.

Немає Pathfinder/серверний запит. Для точної структурованої геометрії використовуйте GetWorldCell/ReadStaticsXY. Guard відсутньої карти повертає колишній no-match sentinel.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Шукає перший graphic у заданому діапазоні у локальній клітині.
#
# String "0xXXXX" першого відповідного graphic; "0x0000" — немає збігу або картка не завантажена.
# Цей graphic=0 також має це уявлення.

Sub Main()
    # Шукає перший graphic у заданому діапазоні у локальній клітині.

    # Шукає перший graphic у заданому діапазоні у локальній клітині.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535))
End Sub
```

**Пояснення параметрів і виконання:**

- Шукає перший graphic у заданому діапазоні у локальній клітині.

### Явний варіант

```vb
# Явний варіант
#
# Шукає перший graphic у заданому діапазоні у локальній клітині.
#
# String "0xXXXX" першого відповідного graphic; "0x0000" — немає збігу або картка не завантажена.
# Цей graphic=0 також має це уявлення.

Sub Main()
    # PrivateGetTile обходить TNext-ланцюжок всіх об'єктів клітини в порядку карти та порівнює
    # graphic>=minTile && graphic<=maxTile. Не фільтрує тільки Static і не враховує hue/висота.

    # PrivateGetTile обходить TNext-ланцюжок всіх об'єктів клітини в порядку карти і порівнює graphic>=minTile && graphic<=maxTile. Не фільтрує тільки Static і не враховує hue/висота.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21))
End Sub
```

**Пояснення параметрів і виконання:**

- PrivateGetTile обходить TNext-ланцюжок всіх об'єктів клітини в порядку карти і порівнює graphic>=minTile && graphic<=maxTile. Не фільтрує тільки Static і не враховує hue/висота.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Шукає перший graphic у заданому діапазоні у локальній клітині.
#
# String "0xXXXX" першого відповідного graphic; "0x0000" — немає збігу або картка не завантажена.
# Цей graphic=0 також має це уявлення.

Sub Main()
    # Немає Pathfinder/серверний запит. Для точної структурованої геометрії використовуйте
    # GetWorldCell/ReadStaticsXY. Guard відсутньої карти повертає колишній no-match sentinel.

    # Немає Pathfinder/серверний запит. Для точної структурованої геометрії використовуйте GetWorldCell/ReadStaticsXY. Guard відсутньої карти повертає колишній no-match sentinel.
    Dim tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535)
    If tile <> "0x0000" Then
        UO.Print(tile)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Немає Pathfinder/серверний запит. Для точної структурованої геометрії використовуйте GetWorldCell/ReadStaticsXY. Guard відсутньої карти повертає колишній no-match sentinel.

---

[ru](API-UO-PrivateGetTile) · [en](API-UO-PrivateGetTile-en) · [uk](API-UO-PrivateGetTile-uk) · [de](API-UO-PrivateGetTile-de) · [fr](API-UO-PrivateGetTile-fr) · [it](API-UO-PrivateGetTile-it) · [es](API-UO-PrivateGetTile-es) · [zh-tw](API-UO-PrivateGetTile-zh-tw) · [ja](API-UO-PrivateGetTile-ja) · [ko](API-UO-PrivateGetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
