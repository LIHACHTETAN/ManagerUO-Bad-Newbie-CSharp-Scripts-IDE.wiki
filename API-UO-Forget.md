# UO.Forget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Без сообщения удаляет сохранённое имя из runtime Objects.

## Точный синтаксис

```text
UO.Forget(name:Any) -> Unit
```

## Параметры

- `name` — Имя записи, преобразуемое в String.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Ветка вызывает state.Objects.Remove. В отличие от DeleteObject, эта форма не печатает подтверждение и не сообщает об отсутствующем имени. Объект игрового мира не удаляется.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Без сообщения удаляет сохранённое имя из runtime Objects. Читается или изменяется состояние `Objects`. Ветка вызывает state.Objects.Remove. В отличие от DeleteObject, эта форма не печатает подтверждение и не сообщает об отсутствующем имени. Объект игрового мира не удаляется.

```csharp
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Удалить временное имя

```vb
# Удалить временное имя
#
# Без сообщения удаляет сохранённое имя из runtime Objects.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Удаляется только связь имени с serial.

    # Удаляется только связь имени с serial.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Разбор параметров и выполнения:**

- Удаляется только связь имени с serial.

### Отсутствующее имя

```vb
# Отсутствующее имя
#
# Без сообщения удаляет сохранённое имя из runtime Objects.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Отсутствующее имя допускается без сообщения.

    # Отсутствующее имя допускается без сообщения.
    UO.Forget('missing-example-name')
END SUB
```

**Разбор параметров и выполнения:**

- Отсутствующее имя допускается без сообщения.

### Имя из переменной

```vb
# Имя из переменной
#
# Без сообщения удаляет сохранённое имя из runtime Objects.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Удаление относится к точной строке name.

    # Удаление относится к точной строке name.
    VAR name = 'temporary'
    UO.EasyObject(name,UO.Self())
    UO.Forget(name)
END SUB
```

**Разбор параметров и выполнения:**

- Удаление относится к точной строке name.

---

[ru](API-UO-Forget) · [en](API-UO-Forget-en) · [uk](API-UO-Forget-uk) · [de](API-UO-Forget-de) · [fr](API-UO-Forget-fr) · [it](API-UO-Forget-it) · [es](API-UO-Forget-es) · [zh-tw](API-UO-Forget-zh-tw) · [ja](API-UO-Forget-ja) · [ko](API-UO-Forget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
