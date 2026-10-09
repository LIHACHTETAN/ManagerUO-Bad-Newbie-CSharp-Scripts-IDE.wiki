# MemoryStream

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Створює порожній двійковий потік у пам'яті сумісних команд, наприклад HTTP_Get(URL,stream).

## Точний синтаксис

```text
MemoryStream() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Object MemoryStream, не Array і не рядок. Його методи: Length()/Position() повертають Integer розмір/позицію в байтах; ReadByte() - 0..255 або -1 в кінці; ToArray() — Array Integer-байтів. Clear(), Rewind(), SaveToFile(fileName) повертають Unit.

## Поведінка

- Параметрів конструктора немає. Clear обнулює довжину та позицію; Rewind ставить позицію на 0; ReadByte просуває її на один байт за успіху.
- ToArray створює копію всіх байтів незалежно від позиції читання. SaveToFile(fileName) повністю записує ці байти у вказаний файл, замінюючи колишній вміст. Батьківська папка має існувати.
- Два окремі MemoryStream() — різні об'єкти навіть з однаковими байтами. Привласнення другої змінної зберігає посилання той самий об'єкт.

### Внутрішні функції: параметри, стан та фактична реалізація

Розібрано створення MemoryStream та наступні операції прикладів. Конструктор створює порожній потік; WriteLn та ReadNumber викликаються потім явно на об'єкті.

#### 1. MemoryStream

Створює порожній двійковий потік у пам'яті сумісних команд, наприклад HTTP_Get(URL,stream). Параметрів конструктора немає. Clear обнулює довжину та позицію; Rewind ставить позицію на 0; ReadByte просуває її на один байт за успіху. ToArray створює копію всіх байтів незалежно від позиції читання. SaveToFile(fileName) повністю записує ці байти у вказаний файл, замінюючи колишній вміст. Батьківська папка має існувати. Два окремі MemoryStream() — різні об'єкти навіть з однаковими байтами. Привласнення другої змінної зберігає посилання той самий об'єкт.

```csharp
public InjectionValue MemoryStream() => new InjectionValue(new MemoryStreamObject());
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; функція `MemoryStream`.

#### 2. MemoryStreamObject

Метод `MemoryStreamObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді.

```csharp
internal MemoryStreamObject() : base("MemoryStream")
        {
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Length", (Func<int>)Length));
            Register(new NativeSubrutineDefinition("Position", (Func<int>)Position));
            Register(new NativeSubrutineDefinition("Rewind", (Action)Rewind));
            Register(new NativeSubrutineDefinition("ReadByte", (Func<int>)ReadByte));
            Register(new NativeSubrutineDefinition("ToArray", (Func<InjectionValue>)ToArray));
            Register(new NativeSubrutineDefinition("SaveToFile", (Action<string>)SaveToFile));
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs`; функція `MemoryStreamObject`.

Підсумок зовнішньої команди: Object, MemoryStream, не Array і не рядок. Його методи: Length()/Position() повертають Integer розмір/позицію в байтах; ReadByte() - 0..255 або -1 в кінці; ToArray() — Array Integer-байтів. Clear(), Rewind(), SaveToFile(fileName) повертають Unit.


## Приклади

### Перевірити порожній потік

```vb
# Перевірити порожній потік
#
# Створює порожній двійковий потік у пам'яті сумісних команд, наприклад HTTP_Get(URL,stream).
#
# Object MemoryStream, не Array і не рядок. Його методи: Length()/Position() повертають Integer
# розмір/позицію в байтах; ReadByte() - 0..255 або -1 в кінці; ToArray() — Array Integer-байтів.
# Clear(), Rewind(), SaveToFile(fileName) повертають Unit.

SUB Main()
    # Аргументів немає; новий потік порожній.
    # Length() дає 0, ReadByte() дає -1. -1 не є допустимим байтом.

    # Аргументів немає; новий потік порожній.
    VAR stream = MemoryStream()
    UO.Print(STR(stream.Length()))
    UO.Print(STR(stream.ReadByte()))
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає; новий потік порожній.
- Length() дає 0, ReadByte() дає -1. -1 не є допустимим байтом.

### Отримати двійкові дані по HTTP

```vb
# Отримати двійкові дані по HTTP
#
# Створює порожній двійковий потік у пам'яті сумісних команд, наприклад HTTP_Get(URL,stream).
#
# Object MemoryStream, не Array і не рядок. Його методи: Length()/Position() повертають Integer
# розмір/позицію в байтах; ReadByte() - 0..255 або -1 в кінці; ToArray() — Array Integer-байтів.
# Clear(), Rewind(), SaveToFile(fileName) повертають Unit.

SUB Main()
    # HTTP_Get отримує URL та об'єкт stream. Використовуйте свій необхідний URL; при запуску цей
    # приклад звертається до мережі.
    # ToArray повертає копію байтів, не декодований текст. Розмір 0 сам по собі не підтверджує
    # успішну HTTP-відповідь; враховуйте договір HTTP_Get.

    # HTTP_Get отримує URL та об'єкт stream. Використовуйте свій необхідний URL; при запуску цей приклад звертається до мережі.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    VAR bytes = stream.ToArray()
    UO.Print('Downloaded bytes: ' + STR(GetArrayLength(bytes)))
END SUB
```

**Пояснення параметрів і виконання:**

- HTTP_Get отримує URL та об'єкт stream. Використовуйте свій необхідний URL; при запуску цей приклад звертається до мережі.
- ToArray повертає копію байтів, не декодований текст. Розмір 0 сам по собі не підтверджує успішну HTTP-відповідь; враховуйте договір HTTP_Get.

### Перечитати перший байт і потім очистити

```vb
# Перечитати перший байт і потім очистити
#
# Створює порожній двійковий потік у пам'яті сумісних команд, наприклад HTTP_Get(URL,stream).
#
# Object MemoryStream, не Array і не рядок. Його методи: Length()/Position() повертають Integer
# розмір/позицію в байтах; ReadByte() - 0..255 або -1 в кінці; ToArray() — Array Integer-байтів.
# Clear(), Rewind(), SaveToFile(fileName) повертають Unit.

SUB Main()
    # Після HTTP_Get перевіряється наявність байтів перед читанням. Rewind повертає позицію на
    # початок.
    # Два читання першого байти збігаються; Clear в кінці видаляє всі дані потоку. Сам об'єкт
    # залишається придатним для наступного запиту.

    # Після HTTP_Get перевіряється наявність байтів перед читанням. Rewind повертає позицію на початок.
    VAR stream = MemoryStream()
    UO.HTTP_Get('https://example.com/', stream)
    IF stream.Length() > 0 THEN
        VAR first = stream.ReadByte()
        stream.Rewind()
        UO.Print(STR(first = stream.ReadByte()))
    END IF
    stream.Clear()
END SUB
```

**Пояснення параметрів і виконання:**

- Після HTTP_Get перевіряється наявність байтів перед читанням. Rewind повертає позицію на початок.
- Два читання першого байти збігаються; Clear в кінці видаляє всі дані потоку. Сам об'єкт залишається придатним для наступного запиту.

---

[ru](API-MemoryStream) · [en](API-MemoryStream-en) · [uk](API-MemoryStream-uk) · [de](API-MemoryStream-de) · [fr](API-MemoryStream-fr) · [it](API-MemoryStream-it) · [es](API-MemoryStream-es) · [zh-tw](API-MemoryStream-zh-tw) · [ja](API-MemoryStream-ja) · [ko](API-MemoryStream-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
