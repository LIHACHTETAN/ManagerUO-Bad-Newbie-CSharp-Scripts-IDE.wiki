# UO.DeleteObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Видаляє збережене ім'я об'єкта з таблиці runtime.

## Точний синтаксис

```text
UO.DeleteObject(name:String) -> Unit
```

## Параметри

- `name` — ім'я String в таблиці Objects; видаляється лише цей запис.

## Повертає

Unit — значення, що повертається, немає.

## Поведінка

- При знайденому імені видаляє запис та друкує підтвердження; за відсутнього імені друкує повідомлення not found. Серверний об'єкт та його вміст не видаляються.

### Внутрішні функції: параметри, стан та фактична реалізація

Нижче показані реальні C#-методи і гілка цієї команди. BASIC-дзвінок використовує контракт параметрів вище; C#-імена наведені для перевірки реалізації і не є додатковими командами UO.

#### 1. DeleteObject

Видаляє збережене ім'я об'єкта з таблиці runtime. У цій стадії викликаються `TryGet`, `Remove`. При знайденому імені видаляє запис та друкує підтвердження; за відсутнього імені друкує повідомлення not found. Серверний об'єкт та його вміст не видаляються.

```csharp
public void DeleteObject(string name)
        {
            if (objects.TryGet(name, out int value))
            {
                objects.Remove(name);
                SystemMessage($"Object {name} has been deleted");
            }
            else
                SystemMessage($"Object {name} not found");
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `DeleteObject`.

Підсумок зовнішньої команди: Unit — значення, що повертається, немає.


## Приклади

### Видалити створене ім'я

```vb
# Видалити створене ім'я
#
# Видаляє збережене ім'я об'єкта з таблиці runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Видаляється лише зв'язок temporary з serial персонажа.

    # Видаляється лише зв'язок temporary з serial персонажа.
    UO.AddObject('temporary',UO.Self())
    UO.DeleteObject('temporary')
END SUB
```

**Пояснення параметрів і виконання:**

- Видаляється лише зв'язок temporary з serial персонажа.

### Відсутнє ім'я

```vb
# Відсутнє ім'я
#
# Видаляє збережене ім'я об'єкта з таблиці runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # Відсутнє ім'я викликає діагностичне повідомлення.

    # Відсутнє ім'я викликає діагностичне повідомлення.
    UO.DeleteObject('missing-example-name')
END SUB
```

**Пояснення параметрів і виконання:**

- Відсутнє ім'я викликає діагностичне повідомлення.

### Зберегти ім'я у змінній

```vb
# Зберегти ім'я у змінній
#
# Видаляє збережене ім'я об'єкта з таблиці runtime.
#
# Unit — значення, що повертається, немає.

SUB Main()
    # String-змінна визначає точну запис, що видаляється.

    # String-змінна визначає точну запис, що видаляється.
    VAR name = 'temporary'
    UO.AddObject(name,UO.Self())
    UO.DeleteObject(name)
END SUB
```

**Пояснення параметрів і виконання:**

- String-змінна визначає точну запис, що видаляється.

---

[ru](API-UO-DeleteObject) · [en](API-UO-DeleteObject-en) · [uk](API-UO-DeleteObject-uk) · [de](API-UO-DeleteObject-de) · [fr](API-UO-DeleteObject-fr) · [it](API-UO-DeleteObject-it) · [es](API-UO-DeleteObject-es) · [zh-tw](API-UO-DeleteObject-zh-tw) · [ja](API-UO-DeleteObject-ja) · [ko](API-UO-DeleteObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
