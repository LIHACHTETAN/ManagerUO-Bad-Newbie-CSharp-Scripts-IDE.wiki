# UO.GetPlayerStatusText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Формирует короткий текст имени и здоровья объекта.

## Точный синтаксис

```text
UO.GetPlayerStatusText(ObjID:Any) -> Any
```

## Параметры

- `ObjID` — Serial/ID конкретного объекта: Integer, десятичная/hex-строка или установленный алиас self, backpack, lasttarget, lastobject либо имя AddObject. Это не graphic/type.

## Возвращает

String в формате "имя HP/MaxHP". Например "Raven 75/100". Для неизвестного объекта обычно " 0/0" с начальным пробелом. Это текст, а не структура, Boolean или открытый статус-гамп.

## Поведение

- Читаются GetName/GetHP/GetMaxHP без запроса обновления. Не разбирайте текст по пробелу для получения ID или HP: имя может содержать пробелы, для чисел используйте отдельные getter-команды.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Формирует короткий текст имени и здоровья объекта. В этой стадии вызываются `GetName`, `GetHP`, `GetMaxHP`. Читаются GetName/GetHP/GetMaxHP без запроса обновления. Не разбирайте текст по пробелу для получения ID или HP: имя может содержать пробелы, для чисел используйте отдельные getter-команды.

```csharp
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetName

Метод `GetName` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetName`.

#### 3. GetHP

Метод `GetHP` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetHP`.

#### 4. GetMaxHP

Метод `GetMaxHP` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMaxHP`.

Итог внешней команды: String в формате "имя HP/MaxHP". Например "Raven 75/100". Для неизвестного объекта обычно " 0/0" с начальным пробелом. Это текст, а не структура, Boolean или открытый статус-гамп.


## Примеры

### Показать своё здоровье

```vb
# Показать своё здоровье
#
# Формирует короткий текст имени и здоровья объекта.
#
# String в формате "имя HP/MaxHP". Например "Raven 75/100". Для неизвестного объекта обычно "
# 0/0" с начальным пробелом. Это текст, а не структура, Boolean или открытый статус-гамп.

SUB Main()
    # ObjID=self — текущий персонаж.
    # Print показывает готовый текст в журнале.

    # ObjID=self — текущий персонаж.
    UO.Print(UO.GetPlayerStatusText('self'))
END SUB
```

**Разбор параметров и выполнения:**

- ObjID=self — текущий персонаж.
- Print показывает готовый текст в журнале.

### Проверить цель перед показом

```vb
# Проверить цель перед показом
#
# Формирует короткий текст имени и здоровья объекта.
#
# String в формате "имя HP/MaxHP". Например "Raven 75/100". Для неизвестного объекта обычно "
# 0/0" с начальным пробелом. Это текст, а не структура, Boolean или открытый статус-гамп.

SUB Main()
    # ObjID=serial последней цели.
    # Exists предотвращает вывод неизвестного объекта как 0/0.

    # ObjID=serial последней цели.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        UO.Print(UO.GetPlayerStatusText(target))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- ObjID=serial последней цели.
- Exists предотвращает вывод неизвестного объекта как 0/0.

### Сохранить два снимка

```vb
# Сохранить два снимка
#
# Формирует короткий текст имени и здоровья объекта.
#
# String в формате "имя HP/MaxHP". Например "Raven 75/100". Для неизвестного объекта обычно "
# 0/0" с начальным пробелом. Это текст, а не структура, Boolean или открытый статус-гамп.

SUB Main()
    # 500 — миллисекунды между чтениями.
    # Сравнивается текст имени/HP, не все характеристики персонажа.

    # 500 — миллисекунды между чтениями.
    VAR before = UO.GetPlayerStatusText('self')
    WAIT(500)
    VAR after = UO.GetPlayerStatusText('self')
    IF before <> after THEN
        UO.Print(after)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 500 — миллисекунды между чтениями.
- Сравнивается текст имени/HP, не все характеристики персонажа.

---

[ru](API-UO-GetPlayerStatusText) · [en](API-UO-GetPlayerStatusText-en) · [uk](API-UO-GetPlayerStatusText-uk) · [de](API-UO-GetPlayerStatusText-de) · [fr](API-UO-GetPlayerStatusText-fr) · [it](API-UO-GetPlayerStatusText-it) · [es](API-UO-GetPlayerStatusText-es) · [zh-tw](API-UO-GetPlayerStatusText-zh-tw) · [ja](API-UO-GetPlayerStatusText-ja) · [ko](API-UO-GetPlayerStatusText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
