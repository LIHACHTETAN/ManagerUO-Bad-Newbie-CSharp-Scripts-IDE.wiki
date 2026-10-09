# UO.Target

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.

## Точный синтаксис

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```

## Параметры

- `object` — Один аргумент: serial/алиас ставится через WaitTargetObject. Без аргументов — CancelTarget.
- `targetKey` — В формах 2/7 аргументов Integer ID target-запроса, обычно UO.TargetID(). Он передаётся прямо в пакет, не является keypress.
- `target` — Форма 2: serial/алиас либо "lasttile". Форма 7: serial объекта; "ground" оставляет serial=0.
- `targetType` — Только форма 7: протокольный тип target, обычно 0 объект, 1 tile. Приводится к byte.
- `type` — Только форма 7: graphic и мировые координаты для tile/неизвестного объекта; graphic/X/Y приводятся к ushort, Z к sbyte. Для известного entity bridge заменяет их актуальными полями entity.
- `x` — Только форма 7: graphic и мировые координаты для tile/неизвестного объекта; graphic/X/Y приводятся к ushort, Z к sbyte. Для известного entity bridge заменяет их актуальными полями entity.
- `y` — Только форма 7: graphic и мировые координаты для tile/неизвестного объекта; graphic/X/Y приводятся к ushort, Z к sbyte. Для известного entity bridge заменяет их актуальными полями entity.
- `z` — Только форма 7: graphic и мировые координаты для tile/неизвестного объекта; graphic/X/Y приводятся к ushort, Z к sbyte. Для известного entity bridge заменяет их актуальными полями entity.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Формы без аргументов/с одним идут по ExecuteLegacyManualAlias и управляют очередью. Формы 2/7 вызывают Target напрямую и отправляют Send_TargetObject, не очередь следующей цели.
- В форме 2 "lasttile" берёт graphic/X/Y/Z сохранённой tile-цели; её отсутствие выводит сообщение. Неизвестный алиас объекта тоже выводит сообщение. Форма 7 при targetType=0 пытается разрешить serial; прочие типы оставляют serial=0.
- Bridge.Target не проверяет активный cursor/совпадение targetKey; передайте актуальный ID. Не используйте старый key от предыдущего запроса. Вызов не ждёт принятия сервером.
- Явные формы 2/7 аргументов отправляют пакет напрямую: отрицательный serial становится 0, targetKey приводится к uint; эта ветка не очищает локальный cursor/очередь и не обновляет TicksTarget. TargetToObject/TargetToTile для активного прицела клиента используют другой путь.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.

Формы без аргументов/с одним идут по ExecuteLegacyManualAlias и управляют очередью. Формы 2/7 вызывают Target напрямую и отправляют Send_TargetObject, не очередь следующей цели.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Target

Формы без аргументов/с одним идут по ExecuteLegacyManualAlias и управляют очередью. Формы 2/7 вызывают Target напрямую и отправляют Send_TargetObject, не очередь следующей цели.

В форме 2 "lasttile" берёт graphic/X/Y/Z сохранённой tile-цели; её отсутствие выводит сообщение. Неизвестный алиас объекта тоже выводит сообщение. Форма 7 при targetType=0 пытается разрешить serial; прочие типы оставляют serial=0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Target`.

#### 3. Target

В форме 2 "lasttile" берёт graphic/X/Y/Z сохранённой tile-цели; её отсутствие выводит сообщение. Неизвестный алиас объекта тоже выводит сообщение. Форма 7 при targetType=0 пытается разрешить serial; прочие типы оставляют serial=0.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Target`.

Bridge.Target не проверяет активный cursor/совпадение targetKey; передайте актуальный ID. Не используйте старый key от предыдущего запроса. Вызов не ждёт принятия сервером.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.

    # Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.
    UO.Target("self")
    UO.Print(UO.Waiting())
    UO.Target()
End Sub
```

**Разбор параметров и выполнения:**

- Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.

### Явный вариант

```vb
# Явный вариант
#
# Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Формы без аргументов/с одним идут по ExecuteLegacyManualAlias и управляют очередью. Формы 2/7
    # вызывают Target напрямую и отправляют Send_TargetObject, не очередь следующей цели.

    # Формы без аргументов/с одним идут по ExecuteLegacyManualAlias и управляют очередью. Формы 2/7 вызывают Target напрямую и отправляют Send_TargetObject, не очередь следующей цели.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "self")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Формы без аргументов/с одним идут по ExecuteLegacyManualAlias и управляют очередью. Формы 2/7 вызывают Target напрямую и отправляют Send_TargetObject, не очередь следующей цели.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge.Target не проверяет активный cursor/совпадение targetKey; передайте актуальный ID. Не
    # используйте старый key от предыдущего запроса. Вызов не ждёт принятия сервером.

    # Bridge.Target не проверяет активный cursor/совпадение targetKey; передайте актуальный ID. Не используйте старый key от предыдущего запроса. Вызов не ждёт принятия сервером.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ())
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge.Target не проверяет активный cursor/совпадение targetKey; передайте актуальный ID. Не используйте старый key от предыдущего запроса. Вызов не ждёт принятия сервером.

---

[ru](API-UO-Target) · [en](API-UO-Target-en) · [uk](API-UO-Target-uk) · [de](API-UO-Target-de) · [fr](API-UO-Target-fr) · [it](API-UO-Target-it) · [es](API-UO-Target-es) · [zh-tw](API-UO-Target-zh-tw) · [ja](API-UO-Target-ja) · [ko](API-UO-Target-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
