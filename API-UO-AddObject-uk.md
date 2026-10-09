# UO.AddObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Зберігає названий serial об'єкта для подальшого використання скриптами. Двоххаргументна форма ставить об'єкт відразу; одноаргументна запускає вибір об'єкта курсором.

## Точний синтаксис

```text
UO.AddObject(name:Any, objectRawId:Any) -> Unit
UO.AddObject(name:String) -> Unit
```

## Параметри

- `name` — непусте ім'я, яким об'єкт буде доступний в runtime.
- `objectRawId` — serial або вже збережене ім'я об'єкта. Одноаргументне навантаження цей параметр не приймає, а запитує вибір об'єкта.

## Повертає

`Unit`. Перевіряйте збережену прив'язку читанням об'єкта на ім'я; дзвінок не повертає serial.

## Поведінка

- При двох аргументах runtime дозволяє `objectRawId` і зберігає serial під `name`. При одному аргументі клієнт запитує вибір об'єкта: вибирається предмет або mobile, але з клітинка карти. Перед вибором колишня прив'язка з такою назвою видаляється; скасування/втрата курсору не відновлює її.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. AddObject

Зберігає названий serial об'єкта для подальшого використання скриптами. Двоххаргументна форма ставить об'єкт відразу; одноаргументна запускає вибір об'єкта курсором. При двох аргументах runtime дозволяє `objectRawId` і зберігає serial під `name`. При одному аргументі клієнт запитує вибір об'єкта: вибирається предмет або mobile, але з клітинка карти. Перед вибором колишня прив'язка з такою назвою видаляється; скасування/втрата курсору не відновлює її.

```csharp
public void AddObject(InjectionValue name, InjectionValue objectRawId) 
            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `AddObject`.

#### 2. AddObject

Метод `AddObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `Set`.

```csharp
public void AddObject(string name, int id)
            => objects.Set(name, id);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `AddObject`.

#### 3. AddObject

Метод `AddObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. На цій стадії викликаються `AddObject`.

```csharp
public void AddObject(string name)
        {
            SystemMessage($"What is {name}");
            bridge.AddObject(name);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `AddObject`.

#### 4. AddObject

Метод `AddObject` виконує наступну ділянку клієнтської реалізації; його аргументи та гілки результату видно у вихідному коді. Читається чи змінюється стан `Objects`.

```csharp
public void AddObject(string name)
        {
            if (string.IsNullOrWhiteSpace(name) || _runtime == null)
            {
                Error("UO.AddObject: object name is empty");
                return;
            }

            _runtime.State.Objects.Remove(name);
            GameObject result = SelectObject();
            if (result is Entity entity)
            {
                _runtime.SetObject(name, (int)entity.Serial);
                ReportStatus($"Object '{name}' = 0x{entity.Serial:X8}");
            }
            else if (result != null)
                Error("UO.AddObject: select an item or mobile, not a map tile");
        }
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `AddObject`.

Підсумок зовнішньої команди `Unit`. Перевіряйте збережену прив'язку читанням об'єкта на ім'я; дзвінок не повертає serial.


## Приклади

### Зберегти serial відомого предмета під зручним ім'ям.

```vb
# Зберегти serial відомого предмета під зручним ім'ям.
#
# Зберігає названий serial об'єкта для подальшого використання скриптами. Двоххаргументна форма
# ставить об'єкт відразу; одноаргументна запускає вибір об'єкта курсором.
#
# `Unit`. Перевіряйте збережену прив'язку читанням об'єкта на ім'я; дзвінок не повертає serial.

SUB Main()
    # Зберегти serial відомого предмета під зручним ім'ям.

    # Зберегти serial відомого предмета під зручним ім'ям.
    UO.AddObject('supplyBox', '0x40012345')
END SUB
```

**Пояснення параметрів і виконання:**

- Зберегти serial відомого предмета під зручним ім'ям.

### Запитати предмет або mobile курсором і назвати його target.

```vb
# Запитати предмет або mobile курсором і назвати його target.
#
# Зберігає названий serial об'єкта для подальшого використання скриптами. Двоххаргументна форма
# ставить об'єкт відразу; одноаргументна запускає вибір об'єкта курсором.
#
# `Unit`. Перевіряйте збережену прив'язку читанням об'єкта на ім'я; дзвінок не повертає serial.

SUB Main()
    # Запитати предмет або mobile курсором і назвати його target.

    # Запитати предмет або mobile курсором і назвати його target.
    UO.AddObject('target')
END SUB
```

**Пояснення параметрів і виконання:**

- Запитати предмет або mobile курсором і назвати його target.

### Повторне збереження імені замінює прив'язку нового serial.

```vb
# Повторне збереження імені замінює прив'язку нового serial.
#
# Зберігає названий serial об'єкта для подальшого використання скриптами. Двоххаргументна форма
# ставить об'єкт відразу; одноаргументна запускає вибір об'єкта курсором.
#
# `Unit`. Перевіряйте збережену прив'язку читанням об'єкта на ім'я; дзвінок не повертає serial.

SUB Main()
    # Повторне збереження імені замінює прив'язку нового serial.

    # Повторне збереження імені замінює прив'язку нового serial.
    VAR selectedSerial = '0x40012345'
    UO.AddObject('supplyBox', selectedSerial)
END SUB
```

**Пояснення параметрів і виконання:**

- Повторне збереження імені замінює прив'язку нового serial.

---

[ru](API-UO-AddObject) · [en](API-UO-AddObject-en) · [uk](API-UO-AddObject-uk) · [de](API-UO-AddObject-de) · [fr](API-UO-AddObject-fr) · [it](API-UO-AddObject-it) · [es](API-UO-AddObject-es) · [zh-tw](API-UO-AddObject-zh-tw) · [ja](API-UO-AddObject-ja) · [ko](API-UO-AddObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
