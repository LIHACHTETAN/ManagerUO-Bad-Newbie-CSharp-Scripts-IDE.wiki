# UO.GetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає числовий graphic предмета або персонажа body.

## Точний синтаксис

```text
UO.GetType(ObjID:Any) -> Any
```

## Параметри

- `ObjID` — Обов'язковий serial/ID ігрового об'єкта або рядковий аліас "self", "backpack", "lasttarget" або ім'я AddObject. Це не graphic/type та не ім'я типу Basic. Щоб прочитати себе, передайте "self"; Форми без аргументів немає.

## Повертає

Integer - graphic/type предмета або body персонажа, наприклад 0x0EED (3821) для золота. Значення 0 повертається, якщо об'єкт не знайдено. GetType не повертає serial чи текст "0x…"; Строкову форму дає GetGraphic.

## Поведінка

- Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері.
- Число 0 може бути припустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а не лише значенням його властивості.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає числовий graphic предмета або персонажа body.

Зареєстровані форми:
```text
UO.GetType(ObjID:Any) -> Any
```

Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері.

Перевірений фрагмент C#:
```csharp
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetGraphics

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Число 0 може бути припустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а не лише значенням його властивості.

Перевірений фрагмент C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGraphics`.

Integer - graphic/type предмета або body персонажа, наприклад 0x0EED (3821) для золота. Значення 0 повертається, якщо об'єкт не знайдено. GetType не повертає serial чи текст "0x…"; Строкову форму дає GetGraphic.


## Приклади

### Порівняти числовий type з константою

```vb
# Порівняти числовий type з константою
#
# Читає числовий graphic предмета або персонажа body.
#
# Integer - graphic/type предмета або body персонажа, наприклад 0x0EED (3821) для золота.
# Значення 0 повертається, якщо об'єкт не знайдено. GetType не повертає serial чи текст "0x…";
# Строкову форму дає GetGraphic.

SUB Main()
    # ObjID = "lastobject" - Аліас конкретного об'єкта.
    # 0x0EED є числом graphic; порівняння не шукає об'єкт з таким serial.

    VAR graphic = UO.GetType('lastobject')
    IF graphic = 0x0EED THEN
        UO.Print('Gold graphic')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- ObjID = "lastobject" - Аліас конкретного об'єкта.
- 0x0EED є числом graphic; порівняння не шукає об'єкт з таким serial.

### Отримати type власного рюкзака

```vb
# Отримати type власного рюкзака
#
# Читає числовий graphic предмета або персонажа body.
#
# Integer - graphic/type предмета або body персонажа, наприклад 0x0EED (3821) для золота.
# Значення 0 повертається, якщо об'єкт не знайдено. GetType не повертає serial чи текст "0x…";
# Строкову форму дає GetGraphic.

SUB Main()
    # ObjID="backpack" – поточний рюкзак.
    # CStr форматує повернене число для виведення.

    VAR graphic = UO.GetType('backpack')
    UO.Print('Backpack type: ' + CStr(graphic))
END SUB
```

**Пояснення параметрів і виконання:**

- ObjID="backpack" – поточний рюкзак.
- CStr форматує повернене число для виведення.

### Перевірити існування об'єкта до читання type

```vb
# Перевірити існування об'єкта до читання type
#
# Читає числовий graphic предмета або персонажа body.
#
# Integer - graphic/type предмета або body персонажа, наприклад 0x0EED (3821) для золота.
# Значення 0 повертається, якщо об'єкт не знайдено. GetType не повертає serial чи текст "0x…";
# Строкову форму дає GetGraphic.

SUB Main()
    # Порожній рядок FindType перевіряється до Exists.
    # Exists повертає логічне 1/0; GetType повертає номер graphic.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.Exists(item) THEN
            UO.Print('Type: ' + CStr(UO.GetType(item)))
        END IF
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Порожній рядок FindType перевіряється до Exists.
- Exists повертає логічне 1/0; GetType повертає номер graphic.

---

[ru](API-UO-GetType) · [en](API-UO-GetType-en) · [uk](API-UO-GetType-uk) · [de](API-UO-GetType-de) · [fr](API-UO-GetType-fr) · [it](API-UO-GetType-it) · [es](API-UO-GetType-es) · [zh-tw](API-UO-GetType-zh-tw) · [ja](API-UO-GetType-ja) · [ko](API-UO-GetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
