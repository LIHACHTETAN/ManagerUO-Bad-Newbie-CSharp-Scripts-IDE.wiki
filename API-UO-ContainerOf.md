# UO.ContainerOf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает непосредственного родителя предмета.

## Точный синтаксис

```text
UO.ContainerOf(name:Any) -> String
```

## Параметры

- `name` — Serial/ID конкретного объекта: Integer, десятичная/hex-строка или установленный алиас self, backpack, lasttarget, lastobject либо имя AddObject. Это не graphic/type.

## Возвращает

String вида "0x40001234" — serial контейнера/персонажа-владельца. Для предмета на земле это "0x00000000" либо "0xFFFFFFFF". Для неизвестного имени/объекта или Mobile — "0x00000000". Это не graphic контейнера, не ID самого предмета и не корневой владелец вложенной сумки.

## Поведение

- Читается поле Container локального предмета, без рекурсивного обхода и обращения к серверу. Проверяйте Exists до интерпретации нулевого результата. Ground использует два допустимых представления.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ContainerOf

Читает непосредственного родителя предмета. В этой стадии вызываются `ContainerOf`. Читается поле Container локального предмета, без рекурсивного обхода и обращения к серверу. Проверяйте Exists до интерпретации нулевого результата. Ground использует два допустимых представления.

```csharp
public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ContainerOf`.

#### 2. ContainerOf

Метод `ContainerOf` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ContainerOf`.

Итог внешней команды: String вида "0x40001234" — serial контейнера/персонажа-владельца. Для предмета на земле это "0x00000000" либо "0xFFFFFFFF". Для неизвестного имени/объекта или Mobile — "0x00000000". Это не graphic контейнера, не ID самого предмета и не корневой владелец вложенной сумки.


## Примеры

### Узнать контейнер предмета

```vb
# Узнать контейнер предмета
#
# Читает непосредственного родителя предмета.
#
# String вида "0x40001234" — serial контейнера/персонажа-владельца. Для предмета на земле это
# "0x00000000" либо "0xFFFFFFFF". Для неизвестного имени/объекта или Mobile — "0x00000000". Это
# не graphic контейнера, не ID самого предмета и не корневой владелец вложенной сумки.

SUB Main()
    # item — serial найденной стопки. type=0x0EED передаётся только FindType.
    # parent обозначает непосредственный рюкзак, не персонажа, в котором находится рюкзак.

    # item — serial найденной стопки. type=0x0EED передаётся только FindType.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.ContainerOf(item)
        UO.Print(CStr(parent))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- item — serial найденной стопки. type=0x0EED передаётся только FindType.
- parent обозначает непосредственный рюкзак, не персонажа, в котором находится рюкзак.

### Узнать владельца рюкзака

```vb
# Узнать владельца рюкзака
#
# Читает непосредственного родителя предмета.
#
# String вида "0x40001234" — serial контейнера/персонажа-владельца. Для предмета на земле это
# "0x00000000" либо "0xFFFFFFFF". Для неизвестного имени/объекта или Mobile — "0x00000000". Это
# не graphic контейнера, не ID самого предмета и не корневой владелец вложенной сумки.

SUB Main()
    # Аргументом является сам рюкзак.
    # Родителем экипированного рюкзака будет serial персонажа.

    # Аргументом является сам рюкзак.
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.ContainerOf(bag)))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Аргументом является сам рюкзак.
- Родителем экипированного рюкзака будет serial персонажа.

### Проверить предмет на земле

```vb
# Проверить предмет на земле
#
# Читает непосредственного родителя предмета.
#
# String вида "0x40001234" — serial контейнера/персонажа-владельца. Для предмета на земле это
# "0x00000000" либо "0xFFFFFFFF". Для неизвестного имени/объекта или Mobile — "0x00000000". Это
# не graphic контейнера, не ID самого предмета и не корневой владелец вложенной сумки.

SUB Main()
    # GetContent("ground") даёт ID предметов вне контейнеров.
    # Оба представления земли допустимы. Одного нулевого родителя без Exists недостаточно для вывода
    # о положении предмета.

    # GetContent("ground") даёт ID предметов вне контейнеров.
    VAR items = UO.GetContent('ground')
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print(CStr(UO.ContainerOf(item)))
        END IF
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- GetContent("ground") даёт ID предметов вне контейнеров.
- Оба представления земли допустимы. Одного нулевого родителя без Exists недостаточно для вывода о положении предмета.

---

[ru](API-UO-ContainerOf) · [en](API-UO-ContainerOf-en) · [uk](API-UO-ContainerOf-uk) · [de](API-UO-ContainerOf-de) · [fr](API-UO-ContainerOf-fr) · [it](API-UO-ContainerOf-it) · [es](API-UO-ContainerOf-es) · [zh-tw](API-UO-ContainerOf-zh-tw) · [ja](API-UO-ContainerOf-ja) · [ko](API-UO-ContainerOf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
