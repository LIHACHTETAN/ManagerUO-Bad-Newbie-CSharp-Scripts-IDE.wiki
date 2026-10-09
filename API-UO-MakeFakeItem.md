# UO.MakeFakeItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Создаёт или изменяет только локальный предмет клиента.

## Точный синтаксис

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```

## Параметры

- `type` — Обязательный graphic 1..65535; не именованный type через ResolveType: эта legacy-ветка использует Arg/Integer.
- `serial` — Необязательный serial предмета. 0 (по умолчанию) выделяет свободный ID из локального диапазона около 0x7FFEFFFF; явный item serial может совпасть с уже загруженным предметом и изменить его локальную модель.
- `count` — Необязательное количество, по умолчанию 1. Неположительное становится 1; максимум 65535.
- `color` — Необязательный hue, по умолчанию 0; ограничивается до 0..65535.
- `x` — Необязательные мировые координаты, по умолчанию self; отрицательные используют self, затем ограничиваются 0..65535. Z всегда текущий Player.Z.
- `y` — Необязательные мировые координаты, по умолчанию self; отрицательные используют self, затем ограничиваются 0..65535. Z всегда текущий Player.Z.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- CreateFakeItem требует Player и допустимый graphic/item serial. GetOrCreateItem возвращает локальную модель; если она в контейнере, удаляет связь. Назначает ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false и IsMulti=false.
- Legacy-команда отбрасывает возвращённый serial. При 0 выводит сообщение об ошибке. Сервер предмет не создаёт: действие не даёт реального предмета, добычи или права переноса. Для примера оставляйте serial=0.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Создаёт или изменяет только локальный предмет клиента.

CreateFakeItem требует Player и допустимый graphic/item serial. GetOrCreateItem возвращает локальную модель; если она в контейнере, удаляет связь. Назначает ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false и IsMulti=false.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. CreateFakeItem

CreateFakeItem требует Player и допустимый graphic/item serial. GetOrCreateItem возвращает локальную модель; если она в контейнере, удаляет связь. Назначает ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false и IsMulti=false.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CreateFakeItem`.

Legacy-команда отбрасывает возвращённый serial. При 0 выводит сообщение об ошибке. Сервер предмет не создаёт: действие не даёт реального предмета, добычи или права переноса. Для примера оставляйте serial=0.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Создаёт или изменяет только локальный предмет клиента.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Создаёт или изменяет только локальный предмет клиента.

    # Создаёт или изменяет только локальный предмет клиента.
    UO.MakeFakeItem(0x0E21)
End Sub
```

**Разбор параметров и выполнения:**

- Создаёт или изменяет только локальный предмет клиента.

### Явный вариант

```vb
# Явный вариант
#
# Создаёт или изменяет только локальный предмет клиента.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # CreateFakeItem требует Player и допустимый graphic/item serial. GetOrCreateItem возвращает
    # локальную модель; если она в контейнере, удаляет связь. Назначает ground container 0xFFFFFFFF,
    # graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false и
    # IsMulti=false.

    # CreateFakeItem требует Player и допустимый graphic/item serial. GetOrCreateItem возвращает локальную модель; если она в контейнере, удаляет связь. Назначает ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false и IsMulti=false.
    UO.MakeFakeItem(0x0E21, 0, 5, 0)
End Sub
```

**Разбор параметров и выполнения:**

- CreateFakeItem требует Player и допустимый graphic/item serial. GetOrCreateItem возвращает локальную модель; если она в контейнере, удаляет связь. Назначает ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false и IsMulti=false.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Создаёт или изменяет только локальный предмет клиента.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Legacy-команда отбрасывает возвращённый serial. При 0 выводит сообщение об ошибке. Сервер
    # предмет не создаёт: действие не даёт реального предмета, добычи или права переноса. Для
    # примера оставляйте serial=0.

    # Legacy-команда отбрасывает возвращённый serial. При 0 выводит сообщение об ошибке. Сервер предмет не создаёт: действие не даёт реального предмета, добычи или права переноса. Для примера оставляйте serial=0.
    UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY())
End Sub
```

**Разбор параметров и выполнения:**

- Legacy-команда отбрасывает возвращённый serial. При 0 выводит сообщение об ошибке. Сервер предмет не создаёт: действие не даёт реального предмета, добычи или права переноса. Для примера оставляйте serial=0.

---

[ru](API-UO-MakeFakeItem) · [en](API-UO-MakeFakeItem-en) · [uk](API-UO-MakeFakeItem-uk) · [de](API-UO-MakeFakeItem-de) · [fr](API-UO-MakeFakeItem-fr) · [it](API-UO-MakeFakeItem-it) · [es](API-UO-MakeFakeItem-es) · [zh-tw](API-UO-MakeFakeItem-zh-tw) · [ja](API-UO-MakeFakeItem-ja) · [ko](API-UO-MakeFakeItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
