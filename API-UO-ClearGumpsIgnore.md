# UO.ClearGumpsIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Очищает оба набора игнорируемых gump ID и gump serial runtime.

## Точный синтаксис

```text
UO.ClearGumpsIgnore() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Не закрывает окна. После очистки GetGumpInfo снова может вернуть снимок ранее игнорируемого gump.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Очищает оба набора игнорируемых gump ID и gump serial runtime. Читается или изменяется состояние `IgnoredGumpIds`, `IgnoredGumpSerials`. Не закрывает окна. После очистки GetGumpInfo снова может вернуть снимок ранее игнорируемого gump.

```csharp
case "cleargumpsignore":
                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Очистить состояние

```vb
# Очистить состояние
#
# Очищает оба набора игнорируемых gump ID и gump serial runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Очищает оба набора игнорируемых gump ID и gump serial runtime.

    # Очищает оба набора игнорируемых gump ID и gump serial runtime.
    UO.ClearGumpsIgnore()
END SUB
```

**Разбор параметров и выполнения:**

- Очищает оба набора игнорируемых gump ID и gump serial runtime.

### Очистить после настройки

```vb
# Очистить после настройки
#
# Очищает оба набора игнорируемых gump ID и gump serial runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Снять добавленное правило игнорирования.

    # Снять добавленное правило игнорирования.
    UO.AddGumpIgnoreByID(0x1234)
    UO.ClearGumpsIgnore()
END SUB
```

**Разбор параметров и выполнения:**

- Снять добавленное правило игнорирования.

### Повторная очистка

```vb
# Повторная очистка
#
# Очищает оба набора игнорируемых gump ID и gump serial runtime.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Очистка пустого набора допустима и не создаёт новую настройку.

    # Очистка пустого набора допустима и не создаёт новую настройку.
    UO.ClearGumpsIgnore()
    UO.ClearGumpsIgnore()
END SUB
```

**Разбор параметров и выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

---

[ru](API-UO-ClearGumpsIgnore) · [en](API-UO-ClearGumpsIgnore-en) · [uk](API-UO-ClearGumpsIgnore-uk) · [de](API-UO-ClearGumpsIgnore-de) · [fr](API-UO-ClearGumpsIgnore-fr) · [it](API-UO-ClearGumpsIgnore-it) · [es](API-UO-ClearGumpsIgnore-es) · [zh-tw](API-UO-ClearGumpsIgnore-zh-tw) · [ja](API-UO-ClearGumpsIgnore-ja) · [ko](API-UO-ClearGumpsIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
