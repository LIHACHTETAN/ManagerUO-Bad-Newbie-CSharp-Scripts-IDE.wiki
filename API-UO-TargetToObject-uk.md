# UO.TargetToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Негайно відповідає вже активний серверний приціл serial об'єкта.

## Точний синтаксис

```text
UO.TargetToObject(ObjID:Any) -> Unit
```

## Параметри

- `ObjID` — Serial/ID предмета або персонажа, число або hex/десятковий рядок, self/backpack/lasttarget/lastobject або збережене ім'я AddObject. Це не type. Перед процесом з іменованим об'єктом перевіряйте Exists; недозволений аліас дає serial 0.

## Повертає

Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

## Поведінка

- Без активного серверного курсору нічого не робить і не створює відкладеної відповіді. Для попередньої підготовки використовуйте WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Локальні ClientRequest* та інші callback-приціли цією командою не обробляються.
- Сервер визначає допустимість цілі. Для відсутнього пам'яті serial відправляється ID з нульовими полями графіки/координат.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Негайно відповідає вже активний серверний приціл serial об'єкта.

Зареєстровані форми:
```text
UO.TargetToObject(ObjID:Any) -> Unit
```

Без активного серверного курсору нічого не робить і не створює відкладеної відповіді. Для попередньої підготовки використовуйте WaitTargetObject/WaitTargetTile/WaitTargetXYZ.

Перевірений фрагмент C#:
```csharp
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. TargetToObject

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Локальні ClientRequest* та інші callback-приціли цією командою не обробляються.

Перевірений фрагмент C#:
```csharp
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TargetToObject`.

Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.


## Приклади

### Відповісти на відкритий приціл

```vb
# Відповісти на відкритий приціл
#
# Негайно відповідає вже активний серверний приціл serial об'єкта.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false,
# serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # Параметри задають самого персонажа.
    # У чергу майбутніх прицілів нічого не додається.

    IF UO.TargetPresent() THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Параметри задають самого персонажа.
- У чергу майбутніх прицілів нічого не додається.

### Спочатку дочекатися прицілу

```vb
# Спочатку дочекатися прицілу
#
# Негайно відповідає вже активний серверний приціл serial об'єкта.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false,
# serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # 3000 - максимум очікування в мілісекундах; дію, що запросило приціл, має бути виконано
    # раніше.
    # Команда викликається лише після появи прицілу; ігрова дія може потім завершитися
    # відмовою сервера.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- 3000 - максимум очікування в мілісекундах; дію, що запросило приціл, має бути виконане раніше.
- Команда викликається лише після появи прицілу; ігрова дія може завершитися відмовою сервера.

### Перевірити відсутність відкладеної відповіді

```vb
# Перевірити відсутність відкладеної відповіді
#
# Негайно відповідає вже активний серверний приціл serial об'єкта.
#
# Unit — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false,
# serial або type. Метадат Any у сумісних форм не змінює фактичний результат Unit.

SUB Main()
    # CancelTarget закриває старий приціл та очищає чергу.
    # За відсутності нового прицілу, виклик не створює очікування. Виведення черги залишається 0, якщо інший
    # скрипт її не змінив.

    UO.CancelTarget()
    UO.TargetToObject('self')
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**Пояснення параметрів і виконання:**

- CancelTarget закриває старий приціл та очищає чергу.
- За відсутності нового прицілу, виклик не створює очікування. Виведення черги залишається 0, якщо інший скрипт її не змінив.

---

[ru](API-UO-TargetToObject) · [en](API-UO-TargetToObject-en) · [uk](API-UO-TargetToObject-uk) · [de](API-UO-TargetToObject-de) · [fr](API-UO-TargetToObject-fr) · [it](API-UO-TargetToObject-it) · [es](API-UO-TargetToObject-es) · [zh-tw](API-UO-TargetToObject-zh-tw) · [ja](API-UO-TargetToObject-ja) · [ko](API-UO-TargetToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
