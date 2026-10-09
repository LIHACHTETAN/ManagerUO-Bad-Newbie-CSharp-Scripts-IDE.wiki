# UO.EquipLastWeapon

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает повторное экипирование последних сохранённых предметов правой и левой руки.

## Точный синтаксис

```text
UO.EquipLastWeapon() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Bridge хранит _lastRightHand и _lastLeftHand. Ненулевой правый serial передаётся Equip(OneHanded), ненулевой левый — Equip(TwoHanded). Пустые записи пропускаются. Это два возможных запроса, а не атомарное подтверждённое восстановление сервером.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Запрашивает повторное экипирование последних сохранённых предметов правой и левой руки. В этой стадии вызываются `EquipLastWeapon`. Bridge хранит _lastRightHand и _lastLeftHand. Ненулевой правый serial передаётся Equip(OneHanded), ненулевой левый — Equip(TwoHanded). Пустые записи пропускаются. Это два возможных запроса, а не атомарное подтверждённое восстановление сервером.

```csharp
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. EquipLastWeapon

Метод `EquipLastWeapon` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void EquipLastWeapon()
        {
            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);
            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `EquipLastWeapon`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Восстановить оружие

```vb
# Восстановить оружие
#
# Запрашивает повторное экипирование последних сохранённых предметов правой и левой руки.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Используются только сохранённые bridge serial рук.

    # Используются только сохранённые bridge serial рук.
    UO.EquipLastWeapon()
END SUB
```

**Разбор параметров и выполнения:**

- Используются только сохранённые bridge serial рук.

### При наличии соединения

```vb
# При наличии соединения
#
# Запрашивает повторное экипирование последних сохранённых предметов правой и левой руки.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Проверка соединения выполняется перед отправкой запросов.

    # Проверка соединения выполняется перед отправкой запросов.
    IF UO.Connected THEN
        UO.EquipLastWeapon()
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Проверка соединения выполняется перед отправкой запросов.

### Процедура восстановления

```vb
# Процедура восстановления
#
# Запрашивает повторное экипирование последних сохранённых предметов правой и левой руки.
#
# Unit — возвращаемого значения нет.

SUB RestoreWeapons()
    # Не возвращает подтверждение экипирования.
    UO.EquipLastWeapon()
END SUB

SUB Main()
    # Полностью объявленный helper вызывает одно восстановление набора рук.

    RestoreWeapons()
END SUB
```

**Разбор параметров и выполнения:**

- Полностью объявленный helper вызывает одно восстановление набора рук.

---

[ru](API-UO-EquipLastWeapon) · [en](API-UO-EquipLastWeapon-en) · [uk](API-UO-EquipLastWeapon-uk) · [de](API-UO-EquipLastWeapon-de) · [fr](API-UO-EquipLastWeapon-fr) · [it](API-UO-EquipLastWeapon-it) · [es](API-UO-EquipLastWeapon-es) · [zh-tw](API-UO-EquipLastWeapon-zh-tw) · [ja](API-UO-EquipLastWeapon-ja) · [ko](API-UO-EquipLastWeapon-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
