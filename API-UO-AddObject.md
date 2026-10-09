# UO.AddObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Сохраняет именованный serial объекта для последующего использования скриптами. Двухаргументная форма задаёт объект сразу; одноаргументная запускает выбор объекта курсором.

## Точный синтаксис

```text
UO.AddObject(name:Any, objectRawId:Any) -> Unit
UO.AddObject(name:String) -> Unit
```

## Параметры

- `name` — непустое имя, по которому объект будет доступен в runtime.
- `objectRawId` — serial или уже сохранённое имя объекта. Одноаргументная перегрузка этот параметр не принимает, а запрашивает выбор объекта.

## Возвращает

`Unit`. Проверяйте сохранённую привязку чтением объекта по имени; вызов не возвращает serial.

## Поведение

- При двух аргументах runtime разрешает `objectRawId` и сохраняет serial под `name`. При одном аргументе клиент запрашивает выбор объекта: выбирается предмет или mobile, но не клетка карты. Перед выбором прежняя привязка с таким именем удаляется; отмена/потеря курсора не восстанавливает её.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. AddObject

Сохраняет именованный serial объекта для последующего использования скриптами. Двухаргументная форма задаёт объект сразу; одноаргументная запускает выбор объекта курсором. При двух аргументах runtime разрешает `objectRawId` и сохраняет serial под `name`. При одном аргументе клиент запрашивает выбор объекта: выбирается предмет или mobile, но не клетка карты. Перед выбором прежняя привязка с таким именем удаляется; отмена/потеря курсора не восстанавливает её.

```csharp
public void AddObject(InjectionValue name, InjectionValue objectRawId) 
            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddObject`.

#### 2. AddObject

Метод `AddObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Set`.

```csharp
public void AddObject(string name, int id)
            => objects.Set(name, id);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddObject`.

#### 3. AddObject

Метод `AddObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `AddObject`.

```csharp
public void AddObject(string name)
        {
            SystemMessage($"What is {name}");
            bridge.AddObject(name);
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddObject`.

#### 4. AddObject

Метод `AddObject` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. Читается или изменяется состояние `Objects`.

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

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `AddObject`.

Итог внешней команды: `Unit`. Проверяйте сохранённую привязку чтением объекта по имени; вызов не возвращает serial.


## Примеры

### Сохранить serial известного предмета под удобным именем.

```vb
# Сохранить serial известного предмета под удобным именем.
#
# Сохраняет именованный serial объекта для последующего использования скриптами. Двухаргументная
# форма задаёт объект сразу; одноаргументная запускает выбор объекта курсором.
#
# `Unit`. Проверяйте сохранённую привязку чтением объекта по имени; вызов не возвращает serial.

SUB Main()
    # Сохранить serial известного предмета под удобным именем.

    # Сохранить serial известного предмета под удобным именем.
    UO.AddObject('supplyBox', '0x40012345')
END SUB
```

**Разбор параметров и выполнения:**

- Сохранить serial известного предмета под удобным именем.

### Запросить выбор предмета или mobile курсором и назвать его target.

```vb
# Запросить выбор предмета или mobile курсором и назвать его target.
#
# Сохраняет именованный serial объекта для последующего использования скриптами. Двухаргументная
# форма задаёт объект сразу; одноаргументная запускает выбор объекта курсором.
#
# `Unit`. Проверяйте сохранённую привязку чтением объекта по имени; вызов не возвращает serial.

SUB Main()
    # Запросить выбор предмета или mobile курсором и назвать его target.

    # Запросить выбор предмета или mobile курсором и назвать его target.
    UO.AddObject('target')
END SUB
```

**Разбор параметров и выполнения:**

- Запросить выбор предмета или mobile курсором и назвать его target.

### Повторное сохранение имени заменяет привязку на новый serial.

```vb
# Повторное сохранение имени заменяет привязку на новый serial.
#
# Сохраняет именованный serial объекта для последующего использования скриптами. Двухаргументная
# форма задаёт объект сразу; одноаргументная запускает выбор объекта курсором.
#
# `Unit`. Проверяйте сохранённую привязку чтением объекта по имени; вызов не возвращает serial.

SUB Main()
    # Повторное сохранение имени заменяет привязку на новый serial.

    # Повторное сохранение имени заменяет привязку на новый serial.
    VAR selectedSerial = '0x40012345'
    UO.AddObject('supplyBox', selectedSerial)
END SUB
```

**Разбор параметров и выполнения:**

- Повторное сохранение имени заменяет привязку на новый serial.

---

[ru](API-UO-AddObject) · [en](API-UO-AddObject-en) · [uk](API-UO-AddObject-uk) · [de](API-UO-AddObject-de) · [fr](API-UO-AddObject-fr) · [it](API-UO-AddObject-it) · [es](API-UO-AddObject-es) · [zh-tw](API-UO-AddObject-zh-tw) · [ja](API-UO-AddObject-ja) · [ko](API-UO-AddObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
