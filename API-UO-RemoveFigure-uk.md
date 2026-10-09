# UO.RemoveFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє локальну фігуру картки за її ID.

## Точний синтаксис

```text
UO.RemoveFigure(FigureID:Any) -> Any
```

## Параметри

- `FigureID` — Integer ID, повернутий AddFigure. Це не serial предмета та не ID gump.

## Повертає

Integer – результат bridge.RemoveMapFigure: 1/0 за наявності видаленої фігури. Запис Runtime видаляється незалежно від результату bridge.

## Поведінка

- Спочатку викликає bridge.RemoveMapFigure, потім state.MapFigures.Remove(id), потім повертає bridge-результат. Невідомий ID не створює фігури і не викликає серверної дії.
- Локальна фігура карти не є предметом світу. Інші фігури та серверна геометрія не змінюються.
- WorldMapGump зберігає малюнки у статичному словнику процесу. Звичайні скрипти/чат/макроси одного світу/профілю мають спільний GetPersistentState та лічильник ID; окремі процеси Manager не ділять малюнки. World.Clear/YokoScripts.Clear і завантаження стану профілю не очищають і не відновлюють цей словник (loader відновлює лише UserStatics). Малюнки можуть пережити зміну світу/профілю в тому самому процесі з урахуванням worldNum; новий стан може повторно виділити наявний ID малюнка. ClearFigures явно очищає малюнки та записи поточного стану. Успіх — запис/видалення даних, не доказ показу.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Видаляє локальну фігуру картки за її ID.

Спочатку викликає bridge.RemoveMapFigure, потім state.MapFigures.Remove(id), потім повертає bridge-результат. Невідомий ID не створює фігури і не викликає серверної дії.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. RemoveMapFigure

Спочатку викликає bridge.RemoveMapFigure, потім state.MapFigures.Remove(id), потім повертає bridge-результат. Невідомий ID не створює фігури і не викликає серверної дії.

Integer – результат bridge.RemoveMapFigure: 1/0 за наявності видаленої фігури. Запис Runtime видаляється незалежно від результату bridge.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RemoveMapFigure`.

#### 3. GetPersistentState

WorldMapGump зберігає малюнки у статичному словнику процесу. Звичайні скрипти/чат/макроси одного світу/профілю мають спільний GetPersistentState та лічильник ID; окремі процеси Manager не ділять малюнки. World.Clear/YokoScripts.Clear і завантаження стану профілю не очищають і не відновлюють цей словник (loader відновлює лише UserStatics). Малюнки можуть пережити зміну світу/профілю в тому самому процесі з урахуванням worldNum; новий стан може повторно виділити наявний ID малюнка. ClearFigures явно очищає малюнки та записи поточного стану. Успіх — запис/видалення даних, не доказ показу.

WorldMapGump зберігає малюнки у статичному словнику процесу. Звичайні скрипти/чат/макроси одного світу/профілю мають спільний GetPersistentState та лічильник ID; окремі процеси Manager не ділять малюнки. World.Clear/YokoScripts.Clear і завантаження стану профілю не очищають і не відновлюють цей словник (loader відновлює лише UserStatics). Малюнки можуть пережити зміну світу/профілю в тому самому процесі з урахуванням worldNum; новий стан може повторно виділити наявний ID малюнка. ClearFigures явно очищає малюнки та записи поточного стану. Успіх — запис/видалення даних, не доказ показу.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функція `GetPersistentState`.

Локальна фігура карти не є предметом світу. Інші фігури та серверна геометрія не змінюються.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Видаляє локальну фігуру картки за її ID.
#
# Integer – результат bridge.RemoveMapFigure: 1/0 за наявності видаленої фігури. Runtime-запис
# видаляється незалежно від результату bridge.

Sub Main()
    # Видаляє локальну фігуру картки за її ID.

    # Видаляє локальну фігуру картки за її ID.
    UO.Print(UO.RemoveFigure(1))
End Sub
```

**Пояснення параметрів і виконання:**

- Видаляє локальну фігуру картки за її ID.

### Явний варіант

```vb
# Явний варіант
#
# Видаляє локальну фігуру картки за її ID.
#
# Integer – результат bridge.RemoveMapFigure: 1/0 за наявності видаленої фігури. Runtime-запис
# видаляється незалежно від результату bridge.

Sub Main()
    # Спочатку викликає bridge.RemoveMapFigure, потім state.MapFigures.Remove(id), потім повертає
    # bridge-результат. Невідомий ID не створює фігури і не викликає серверної дії.

    # Спочатку викликає bridge.RemoveMapFigure, потім state.MapFigures.Remove(id), потім повертає bridge-результат. Невідомий ID не створює фігури і не викликає серверної дії.
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.RemoveFigure(id))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Спочатку викликає bridge.RemoveMapFigure, потім state.MapFigures.Remove(id), потім повертає bridge-результат. Невідомий ID не створює фігури і не викликає серверної дії.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Видаляє локальну фігуру картки за її ID.
#
# Integer – результат bridge.RemoveMapFigure: 1/0 за наявності видаленої фігури. Runtime-запис
# видаляється незалежно від результату bridge.

Sub Main()
    # Локальна фігура карти не є предметом світу. Інші фігури та серверна геометрія не
    # змінюються.

    # Локальна фігура карти не є предметом світу. Інші фігури та серверна геометрія не змінюються.
    Dim id = 1
    Dim first = UO.RemoveFigure(id)
    Dim second = UO.RemoveFigure(id)
    UO.Print(STR(first) & " " & STR(second))
End Sub
```

**Пояснення параметрів і виконання:**

- Локальна фігура карти не є предметом світу. Інші фігури та серверна геометрія не змінюються.

---

[ru](API-UO-RemoveFigure) · [en](API-UO-RemoveFigure-en) · [uk](API-UO-RemoveFigure-uk) · [de](API-UO-RemoveFigure-de) · [fr](API-UO-RemoveFigure-fr) · [it](API-UO-RemoveFigure-it) · [es](API-UO-RemoveFigure-es) · [zh-tw](API-UO-RemoveFigure-zh-tw) · [ja](API-UO-RemoveFigure-ja) · [ko](API-UO-RemoveFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
