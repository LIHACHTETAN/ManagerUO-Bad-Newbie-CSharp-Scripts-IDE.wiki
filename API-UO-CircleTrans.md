# UO.CircleTrans

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает или меняет настройку круга прозрачности активного профиля.

## Точный синтаксис

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled:Integer) -> Unit
```

## Параметры

- `enabled` — Integer: 0 выключает, любое ненулевое значение включает. Без аргумента настройка только читается.

## Возвращает

Без аргумента Integer 1/0; форма с аргументом возвращает Unit.

## Поведение

- Чтение при отсутствии профиля даёт 0. Запись при отсутствии профиля печатает ошибку; при наличии профиля меняет UseCircleOfTransparency и сохраняет профиль. Это визуальная настройка клиента.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. CircleTrans

Читает или меняет настройку круга прозрачности активного профиля. В этой стадии вызываются `CircleTrans`. Чтение при отсутствии профиля даёт 0. Запись при отсутствии профиля печатает ошибку; при наличии профиля меняет UseCircleOfTransparency и сохраняет профиль. Это визуальная настройка клиента.

```csharp
public int CircleTrans() => bridge.CircleTrans();
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CircleTrans`.

#### 2. CircleTrans

Метод `CircleTrans` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `CircleTrans`.

```csharp
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CircleTrans`.

#### 3. CircleTrans

Метод `CircleTrans` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CircleTrans`.

#### 4. CircleTrans

Метод `CircleTrans` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void CircleTrans(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.CircleTrans: no active profile");
                return;
            }
            ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CircleTrans`.

Итог внешней команды: Без аргумента Integer 1/0; форма с аргументом возвращает Unit.


## Примеры

### Прочитать настройку

```vb
# Прочитать настройку
#
# Читает или меняет настройку круга прозрачности активного профиля.
#
# Без аргумента Integer 1/0; форма с аргументом возвращает Unit.

SUB Main()
    # Чтение не меняет профиль.

    # Чтение не меняет профиль.
    VAR enabled = UO.CircleTrans()
    UO.Print(STR(enabled))
END SUB
```

**Разбор параметров и выполнения:**

- Чтение не меняет профиль.

### Включить прозрачность

```vb
# Включить прозрачность
#
# Читает или меняет настройку круга прозрачности активного профиля.
#
# Без аргумента Integer 1/0; форма с аргументом возвращает Unit.

SUB Main()
    # Запись сохраняет включённый круг прозрачности.

    # Запись сохраняет включённый круг прозрачности.
    UO.CircleTrans(1)
END SUB
```

**Разбор параметров и выполнения:**

- Запись сохраняет включённый круг прозрачности.

### Восстановить прежнее значение

```vb
# Восстановить прежнее значение
#
# Читает или меняет настройку круга прозрачности активного профиля.
#
# Без аргумента Integer 1/0; форма с аргументом возвращает Unit.

SUB Main()
    # Сохранённый флаг восстанавливается после временной смены настройки.

    # Сохранённый флаг восстанавливается после временной смены настройки.
    VAR previous = UO.CircleTrans()
    UO.CircleTrans(0)
    UO.CircleTrans(previous)
END SUB
```

**Разбор параметров и выполнения:**

- Сохранённый флаг восстанавливается после временной смены настройки.

---

[ru](API-UO-CircleTrans) · [en](API-UO-CircleTrans-en) · [uk](API-UO-CircleTrans-uk) · [de](API-UO-CircleTrans-de) · [fr](API-UO-CircleTrans-fr) · [it](API-UO-CircleTrans-it) · [es](API-UO-CircleTrans-es) · [zh-tw](API-UO-CircleTrans-zh-tw) · [ja](API-UO-CircleTrans-ja) · [ko](API-UO-CircleTrans-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
