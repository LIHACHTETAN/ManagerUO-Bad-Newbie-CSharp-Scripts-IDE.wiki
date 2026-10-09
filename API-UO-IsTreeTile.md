# UO.IsTreeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Проверяет признаки клетки по локальным данным карты.

## Точный синтаксис

```text
UO.IsTreeTile(x:Any, y:Any) -> Integer
```

## Параметры

- `x` — Integer X клетки текущей карты; мировая координата, не экранный пиксель.
- `y` — Integer Y клетки текущей карты; мировая координата, не экранный пиксель.

## Возвращает

Integer Boolean: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или клетка/карта недоступна.

## Поведение

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsTreeTile: Static/Multi, распознанный StaticFilters.IsTree.
- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. IsTreeTile

Проверяет признаки клетки по локальным данным карты.

AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsTreeTile: Static/Multi, распознанный StaticFilters.IsTree.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `IsTreeTile`.

#### 2. IsTreeTile

AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsTreeTile: Static/Multi, распознанный StaticFilters.IsTree.

Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsTreeTile`.

#### 3. AnyTileAt

Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

Integer Boolean: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или клетка/карта недоступна.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `AnyTileAt`.

Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Проверяет признаки клетки по локальным данным карты.
#
# Integer Boolean: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или
# клетка/карта недоступна.

Sub Main()
    # Проверяет признаки клетки по локальным данным карты.

    # Проверяет признаки клетки по локальным данным карты.
    UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()))
End Sub
```

**Разбор параметров и выполнения:**

- Проверяет признаки клетки по локальным данным карты.

### Явный вариант

```vb
# Явный вариант
#
# Проверяет признаки клетки по локальным данным карты.
#
# Integer Boolean: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или
# клетка/карта недоступна.

Sub Main()
    # AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsTreeTile: Static/Multi,
    # распознанный StaticFilters.IsTree.

    # AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsTreeTile: Static/Multi, распознанный StaticFilters.IsTree.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsTreeTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsTreeTile: Static/Multi, распознанный StaticFilters.IsTree.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Проверяет признаки клетки по локальным данным карты.
#
# Integer Boolean: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или
# клетка/карта недоступна.

Sub Main()
    # Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса,
    # проходимость, дальность или разрешение сервера на добычу.

    # Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.
    Dim x = UO.GetX()
    Dim y = UO.GetY()
    Dim before = UO.IsTreeTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsTreeTile(x, y))
End Sub
```

**Разбор параметров и выполнения:**

- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

---

[ru](API-UO-IsTreeTile) · [en](API-UO-IsTreeTile-en) · [uk](API-UO-IsTreeTile-uk) · [de](API-UO-IsTreeTile-de) · [fr](API-UO-IsTreeTile-fr) · [it](API-UO-IsTreeTile-it) · [es](API-UO-IsTreeTile-es) · [zh-tw](API-UO-IsTreeTile-zh-tw) · [ja](API-UO-IsTreeTile-ja) · [ko](API-UO-IsTreeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
