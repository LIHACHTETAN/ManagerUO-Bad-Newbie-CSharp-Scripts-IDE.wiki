# UO.GetColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає hue об'єкта та форматує його як шістнадцятковий рядок.

## Точний синтаксис

```text
UO.GetColor() -> String
UO.GetColor(id:Any) -> String
```

## Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використовується self.

## Повертає

String типу "0x0481" - код hue / кольору, чотири hex-цифри після 0x. Для відсутнього об'єкта повертається "0x0000"; цей же код буває біля незабарвленого предмета. Колір не є graphic/type або унікальним serial.

## Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetColor

Читає hue об'єкта та форматує його як шістнадцятковий рядок. Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається. Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

```csharp
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetColor`.

#### 2. GetColor

Метод `GetColor` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetColor`.

```csharp
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetColor`.

#### 3. GetColor

Метод `GetColor` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetColor`.

Підсумок зовнішньої команди: String виду "0x0481" - код hue / кольору, чотири hex-цифри після 0x. Для відсутнього об'єкта повертається "0x0000"; цей же код буває біля незабарвленого предмета. Колір не є graphic/type або унікальним serial.


## Приклади

### Дізнатись колір останнього предмета

```vb
# Дізнатись колір останнього предмета
#
# Читає hue об'єкта та форматує його як шістнадцятковий рядок.
#
# String типу "0x0481" - код hue / кольору, чотири hex-цифри після 0x. Для відсутнього об'єкта
# повертається "0x0000"; цей же код буває біля незабарвленого предмета. Колір не є graphic/type
# або унікальним serial.

SUB Main()
    # id=lastobject — останній використаний об'єкт.
    # Результат вже є hex-рядком і не вимагає Int2Hex.

    # id=lastobject — останній використаний об'єкт.
    VAR hue = UO.GetColor('lastobject')
    UO.Print(hue)
END SUB
```

**Пояснення параметрів і виконання:**

- id=lastobject — останній використаний об'єкт.
- Результат вже є hex-рядком і не вимагає Int2Hex.

### Шукати предмет того ж кольору

```vb
# Шукати предмет того ж кольору
#
# Читає hue об'єкта та форматує його як шістнадцятковий рядок.
#
# String типу "0x0481" - код hue / кольору, чотири hex-цифри після 0x. Для відсутнього об'єкта
# повертається "0x0000"; цей же код буває біля незабарвленого предмета. Колір не є graphic/type
# або унікальним serial.

SUB Main()
    # type та hue - різні ознаки зразка; FindType приймає обидва hex-подання.
    # match - знайдений serial або порожній рядок. Колір не замінює type.

    # type та hue - різні ознаки зразка; FindType приймає обидва hex-подання.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        VAR type = UO.GetGraphic(sample)
        VAR hue = UO.GetColor(sample)
        VAR match = UO.FindType(type, hue, 'backpack')
        UO.Print(match)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- type та hue - різні ознаки зразка; FindType приймає обидва hex-подання.
- match - знайдений serial або порожній рядок. Колір не замінює type.

### Перекласти hue на ціле для порівняння

```vb
# Перекласти hue на ціле для порівняння
#
# Читає hue об'єкта та форматує його як шістнадцятковий рядок.
#
# String типу "0x0481" - код hue / кольору, чотири hex-цифри після 0x. Для відсутнього об'єкта
# повертається "0x0000"; цей же код буває біля незабарвленого предмета. Колір не є graphic/type
# або унікальним serial.

SUB Main()
    # GetColor читає self; Hex2Int перетворює hex-текст у Integer.
    # Нульовий hue сам по собі не повідомляє, чи є персонаж у світі.

    # GetColor читає self; Hex2Int перетворює hex-текст у Integer.
    VAR hue = UO.Hex2Int(UO.GetColor('self'))
    IF hue = 0 THEN
        UO.Print('Hue is zero')
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- GetColor читає self; Hex2Int перетворює hex-текст у Integer.
- Нульовий hue сам по собі не повідомляє, чи є персонаж у світі.

---

[ru](API-UO-GetColor) · [en](API-UO-GetColor-en) · [uk](API-UO-GetColor-uk) · [de](API-UO-GetColor-de) · [fr](API-UO-GetColor-fr) · [it](API-UO-GetColor-it) · [es](API-UO-GetColor-es) · [zh-tw](API-UO-GetColor-zh-tw) · [ja](API-UO-GetColor-ja) · [ko](API-UO-GetColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
