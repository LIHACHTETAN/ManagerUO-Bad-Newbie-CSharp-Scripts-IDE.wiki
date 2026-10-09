# UO.EasyObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Сохраняет имя объекта без интерактивного запроса target.

## Точный синтаксис

```text
UO.EasyObject(name:Any) -> Unit
UO.EasyObject(name:Any, object:Any) -> Unit
```

## Параметры

- `name` — Имя записи runtime Objects, преобразуемое в String.
- `object` — Необязательный serial/ссылка. Без него сохраняется GetLastObject.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- State.Objects.Set заменяет запись имени. Одноаргументная форма использует последний использованный объект, а не LastTarget. Наличие объекта в мире отдельно не проверяется этой веткой.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Сохраняет имя объекта без интерактивного запроса target. В этой стадии вызываются `GetLastObject`. Читается или изменяется состояние `Objects`. State.Objects.Set заменяет запись имени. Одноаргументная форма использует последний использованный объект, а не LastTarget. Наличие объекта в мире отдельно не проверяется этой веткой.

```csharp
case "easyobject":
                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));
                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());
                    break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. GetLastObject

Метод `GetLastObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLastObject`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Сохранить последний объект

```vb
# Сохранить последний объект
#
# Сохраняет имя объекта без интерактивного запроса target.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Имя получает текущий LastObject.

    # Имя получает текущий LastObject.
    UO.EasyObject('last-used')
END SUB
```

**Разбор параметров и выполнения:**

- Имя получает текущий LastObject.

### Сохранить себя

```vb
# Сохранить себя
#
# Сохраняет имя объекта без интерактивного запроса target.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Двухаргументная форма сохраняет переданный serial.

    # Двухаргументная форма сохраняет переданный serial.
    UO.EasyObject('me',UO.Self())
END SUB
```

**Разбор параметров и выполнения:**

- Двухаргументная форма сохраняет переданный serial.

### Удалить временную запись

```vb
# Удалить временную запись
#
# Сохраняет имя объекта без интерактивного запроса target.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Forget удаляет только сохранённую связь имени.

    # Forget удаляет только сохранённую связь имени.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Разбор параметров и выполнения:**

- Forget удаляет только сохранённую связь имени.

---

[ru](API-UO-EasyObject) · [en](API-UO-EasyObject-en) · [uk](API-UO-EasyObject-uk) · [de](API-UO-EasyObject-de) · [fr](API-UO-EasyObject-fr) · [it](API-UO-EasyObject-it) · [es](API-UO-EasyObject-es) · [zh-tw](API-UO-EasyObject-zh-tw) · [ja](API-UO-EasyObject-ja) · [ko](API-UO-EasyObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
