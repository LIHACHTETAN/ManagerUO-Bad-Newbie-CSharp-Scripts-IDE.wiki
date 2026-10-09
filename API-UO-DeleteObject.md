# UO.DeleteObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет сохранённое имя объекта из таблицы runtime.

## Точный синтаксис

```text
UO.DeleteObject(name:String) -> Unit
```

## Параметры

- `name` — String имени в таблице Objects; удаляется только эта запись.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- При найденном имени удаляет запись и печатает подтверждение; при отсутствующем имени печатает сообщение not found. Серверный объект и его содержимое не удаляются.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. DeleteObject

Удаляет сохранённое имя объекта из таблицы runtime. В этой стадии вызываются `TryGet`, `Remove`. При найденном имени удаляет запись и печатает подтверждение; при отсутствующем имени печатает сообщение not found. Серверный объект и его содержимое не удаляются.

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

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DeleteObject`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Удалить созданное имя

```vb
# Удалить созданное имя
#
# Удаляет сохранённое имя объекта из таблицы runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Удаляется только связь temporary с serial персонажа.

    # Удаляется только связь temporary с serial персонажа.
    UO.AddObject('temporary',UO.Self())
    UO.DeleteObject('temporary')
END SUB
```

**Разбор параметров и выполнения:**

- Удаляется только связь temporary с serial персонажа.

### Отсутствующее имя

```vb
# Отсутствующее имя
#
# Удаляет сохранённое имя объекта из таблицы runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Отсутствующее имя вызывает диагностическое сообщение.

    # Отсутствующее имя вызывает диагностическое сообщение.
    UO.DeleteObject('missing-example-name')
END SUB
```

**Разбор параметров и выполнения:**

- Отсутствующее имя вызывает диагностическое сообщение.

### Сохранить имя в переменной

```vb
# Сохранить имя в переменной
#
# Удаляет сохранённое имя объекта из таблицы runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # String-переменная определяет точную удаляемую запись.

    # String-переменная определяет точную удаляемую запись.
    VAR name = 'temporary'
    UO.AddObject(name,UO.Self())
    UO.DeleteObject(name)
END SUB
```

**Разбор параметров и выполнения:**

- String-переменная определяет точную удаляемую запись.

---

[ru](API-UO-DeleteObject) · [en](API-UO-DeleteObject-en) · [uk](API-UO-DeleteObject-uk) · [de](API-UO-DeleteObject-de) · [fr](API-UO-DeleteObject-fr) · [it](API-UO-DeleteObject-it) · [es](API-UO-DeleteObject-es) · [zh-tw](API-UO-DeleteObject-zh-tw) · [ja](API-UO-DeleteObject-ja) · [ko](API-UO-DeleteObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
