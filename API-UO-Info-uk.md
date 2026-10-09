# UO.Info

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Показує відомості про завантажений предмет або персонаж: serial, graphic/type, колір, координати та властивості об'єкта.

## Точний синтаксис

```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

## Параметри

- `object` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists. У формі без аргументу звичайна процедура використовує lasttarget; Інтерактивна команда пропонує вибрати об'єкт мишею.

## Повертає

Unit — значення, що повертається, немає. Результат не можна присвоїти як serial, graphic/type, кількість або true/false. Інформація виводиться в інтерфейс/журнал, а не повертається до скрипту.

## Поведінка

- У командному рядку/командному макросі info без аргументу відкриває приціл, потім вікно Basic Object Information та повідомлення. info serial відразу відкриває вікно та виводить відомості без прицілу.
- У звичайному SUB/FUNCTION, у тому числі AutoLoad, Info виводить текст у журнал і не створює вікно або ручний приціл. Для програмного читання окремих значень використовуйте GetSerial/GetGraphic/GetX/GetQuantity та інші getters.
- Тип об'єкта визначає додаткові поля: предмет має Container, Layer, Amount; у персонажа - HP/Mana/Stamina, notoriety та інші стани. Недоступний об'єкт дає повідомлення, а не інформацію про інший об'єкт.
- Info відноситься до об'єктів; InfoGump/InfoGumps – до серверних вікон, InfoTile – до землі/статики.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Показує відомості про завантажений предмет або персонаж: serial, graphic/type, колір, координати та властивості об'єкта.

Зареєстровані форми:
```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

У командному рядку/командному макросі info без аргументу відкриває приціл, потім вікно Basic Object Information та повідомлення. info serial відразу відкриває вікно та виводить відомості без прицілу.

Перевірений фрагмент C#:
```csharp
case "info":
                {
                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)
                        break;
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage(bridge.GetObjectInfoText(id));
                    break;
                }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveObjectInfoTarget

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

У звичайному SUB/FUNCTION, у тому числі AutoLoad, Info виводить текст у журнал і не створює вікно або ручний приціл. Для програмного читання окремих значень використовуйте GetSerial/GetGraphic/GetX/GetQuantity та інші getters.

Перевірений фрагмент C#:
```csharp
public int RequestInteractiveObjectInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected is Entity;
                    string result = valid
                        ? FormatObjectInfo((Entity)selected)
                        : "UO.Info: select an item or mobile; the selected target is not an object.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Object Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.Info: target an item or mobile.");
                return 1;
            });
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RequestInteractiveObjectInfoTarget`.

#### 3. GetObjectInfoText

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Тип об'єкта визначає додаткові поля: предмет має Container, Layer, Amount; у персонажа - HP/Mana/Stamina, notoriety та інші стани. Недоступний об'єкт дає повідомлення, а не інформацію про інший об'єкт.

Перевірений фрагмент C#:
```csharp
public string GetObjectInfoText(int id) => Invoke(() =>
        {
            uint serial = unchecked((uint)id);
            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)
                return $"UO.Info: object is unavailable: 0x{serial:X8}";

            string result = FormatObjectInfo(entity);
            OpenInteractiveInfoGump("Basic Object Information", result);
            return result;
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetObjectInfoText`.

Unit — значення, що повертається, немає. Результат не можна присвоїти як serial, graphic/type, кількість або true/false. Інформація виводиться в інтерфейс/журнал, а не повертається до скрипту.


## Приклади

### Відомості про себе зі скрипту

```vb
# Відомості про себе зі скрипту
#
# Показує відомості про завантажений предмет або персонаж: serial, graphic/type, колір,
# координати та властивості об'єкта.
#
# Unit — значення, що повертається, немає. Результат не можна присвоїти як serial, graphic/type,
# кількість або true/false. Інформація виводиться в інтерфейс/журнал, а не повертається до скрипту.

SUB Main()
    # object = self - власний персонаж.
    # Текст виводиться до журналу. У Info немає рядка, що повертається.

    UO.Info('self')
END SUB
```

**Пояснення параметрів і виконання:**

- object = self - власний персонаж.
- Текст виводиться до журналу. У Info немає рядка, що повертається.

### Перевірити іменований об'єкт

```vb
# Перевірити іменований об'єкт
#
# Показує відомості про завантажений предмет або персонаж: serial, graphic/type, колір,
# координати та властивості об'єкта.
#
# Unit — значення, що повертається, немає. Результат не можна присвоїти як serial, graphic/type,
# кількість або true/false. Інформація виводиться в інтерфейс/журнал, а не повертається до скрипту.

SUB Main()
    # chest має бути заданий через AddObject; це serial скрині.
    # Exists запобігає запиту відомостей про відсутній об'єкт.

    IF UO.Exists('chest') THEN
        UO.Info('chest')
    ELSE
        UO.Print('Chest is not loaded')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- chest має бути заданий через AddObject; це serial скрині.
- Exists запобігає запиту відомостей про відсутній об'єкт.

### Остання мета та окреме читання type

```vb
# Остання мета та окреме читання type
#
# Показує відомості про завантажений предмет або персонаж: serial, graphic/type, колір,
# координати та властивості об'єкта.
#
# Unit — значення, що повертається, немає. Результат не можна присвоїти як serial, graphic/type,
# кількість або true/false. Інформація виводиться в інтерфейс/журнал, а не повертається до скрипту.

SUB Main()
    # Info() у цій процедурі вибирає lasttarget.
    # GetGraphic окремо повертає числовий graphic/type. Сам Info нічого не повертає.

    IF UO.Exists('lasttarget') THEN
        UO.Info()
        VAR graphic = UO.GetGraphic('lasttarget')
        UO.Print(UO.Int2Hex(graphic))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Info() у цій процедурі вибирає lasttarget.
- GetGraphic окремо повертає числовий graphic/type. Сам Info нічого не повертає.

---

[ru](API-UO-Info) · [en](API-UO-Info-en) · [uk](API-UO-Info-uk) · [de](API-UO-Info-de) · [fr](API-UO-Info-fr) · [it](API-UO-Info-it) · [es](API-UO-Info-es) · [zh-tw](API-UO-Info-zh-tw) · [ja](API-UO-Info-ja) · [ko](API-UO-Info-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
