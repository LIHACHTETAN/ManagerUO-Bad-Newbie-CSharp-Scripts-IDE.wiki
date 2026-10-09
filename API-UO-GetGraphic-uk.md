# UO.GetGraphic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає graphic предмета або body персонажа та повертає його у шістнадцятковому тексті.

## Точний синтаксис

```text
UO.GetGraphic() -> String
UO.GetGraphic(id:Integer) -> String
UO.GetGraphic(id:String) -> String
```

## Параметри

- `id` — Serial конкретного об'єкта або аліас, що дозволяється, наприклад "self", "backpack", "lasttarget" або ім'я, збережене AddObject. Graphic/type сюди не передається. У формі без аргументів використовується self.

## Повертає

String виду "0x0EED" - графічний type/body об'єкт. Це не унікальний ID/serial. Для невідомого об'єкту bridge повертає graphic 0, який форматується як "0x0000". Команда не повертає true/false.

## Поведінка

- Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері.
- Число 0 може бути припустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а не лише значенням його властивості.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. GetGraphics

Читає graphic предмета або body персонажа та повертає його у шістнадцятковому тексті. Команда читає локальні дані клієнта. Вона не надсилає target і не змінює об'єкт на сервері. Число 0 може бути припустимим значенням даних. Відсутність об'єкта перевіряйте Exists(serial), а не лише значенням його властивості.

```csharp
public string GetGraphics() => GetGraphics(bridge.Self);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetGraphics`.

#### 2. GetGraphics

Метод `GetGraphics` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetGraphics`.

#### 3. GetGraphics

Метод `GetGraphics` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `GetGraphics`.

```csharp
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GetGraphics`.

#### 4. GetGraphics

Метод `GetGraphics` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetGraphics`.

Підсумок зовнішньої команди: String виду "0x0EED" - графічний type/body об'єкт. Це не унікальний ID/serial. Для невідомого об'єкту bridge повертає graphic 0, який форматується як "0x0000". Команда не повертає true/false.


## Приклади

### Перевірити type знайденого предмета

```vb
# Перевірити type знайденого предмета
#
# Читає graphic предмета або body персонажа та повертає його у шістнадцятковому тексті.
#
# String виду "0x0EED" - графічний type/body об'єкт. Це не унікальний ID/serial. Для невідомого
# об'єкту bridge повертає graphic 0, який форматується як "0x0000". Команда не повертає
# true/false.

SUB Main()
    # FindType отримує золото type і повертає serial.
    # GetGraphic(serial) повертає текст "0x0EED"; змінні item та graphic мають різний зміст.

    # FindType отримує золото type і повертає serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetGraphic(item)
        UO.Print('Graphic: ' + graphic)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- FindType отримує золото type і повертає serial.
- GetGraphic(serial) повертає текст "0x0EED"; змінні item та graphic мають різний зміст.

### Прочитати body свого персонажа

```vb
# Прочитати body свого персонажа
#
# Читає graphic предмета або body персонажа та повертає його у шістнадцятковому тексті.
#
# String виду "0x0EED" - графічний type/body об'єкт. Це не унікальний ID/serial. Для невідомого
# об'єкту bridge повертає graphic 0, який форматується як "0x0000". Команда не повертає
# true/false.

SUB Main()
    # Форма без аргументу використовує self.
    # body – код зовнішнього вигляду персонажа, а не його serial.

    # Форма без аргументу використовує self.
    VAR body = UO.GetGraphic()
    UO.Print('Body graphic: ' + body)
END SUB
```

**Пояснення параметрів і виконання:**

- Форма без аргументу використовує self.
- body – код зовнішнього вигляду персонажа, а не його serial.

### Передати прочитаний graphic у новий пошук

```vb
# Передати прочитаний graphic у новий пошук
#
# Читає graphic предмета або body персонажа та повертає його у шістнадцятковому тексті.
#
# String виду "0x0EED" - графічний type/body об'єкт. Це не унікальний ID/serial. Для невідомого
# об'єкту bridge повертає graphic 0, який форматується як "0x0000". Команда не повертає
# true/false.

SUB Main()
    # lastobject - зразок; graphic — рядок hex, який FindType приймає як type.
    # -1 припускає будь-який колір, backpack задає область пошуку. sameType знову є serial.

    # lastobject - зразок; graphic — рядок hex, який FindType приймає як type.
    VAR graphic = UO.GetGraphic('lastobject')
    VAR sameType = UO.FindType(graphic, -1, 'backpack')
    IF sameType <> '' THEN
        UO.Print('Matching serial: ' + sameType)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- lastobject - зразок; graphic — рядок hex, який FindType приймає як type.
- -1 припускає будь-який колір, backpack задає область пошуку. sameType знову є serial.

---

[ru](API-UO-GetGraphic) · [en](API-UO-GetGraphic-en) · [uk](API-UO-GetGraphic-uk) · [de](API-UO-GetGraphic-de) · [fr](API-UO-GetGraphic-fr) · [it](API-UO-GetGraphic-it) · [es](API-UO-GetGraphic-es) · [zh-tw](API-UO-GetGraphic-zh-tw) · [ja](API-UO-GetGraphic-ja) · [ko](API-UO-GetGraphic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
