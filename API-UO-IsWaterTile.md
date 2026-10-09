# UO.IsWaterTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Проверяет признаки клетки по локальным данным карты.

## Точный синтаксис

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```

## Параметры

- `x` — Integer X клетки текущей карты; мировая координата, не экранный пиксель.
- `y` — Integer Y клетки текущей карты; мировая координата, не экранный пиксель.

## Возвращает

Integer Boolean: 1 — найден объект, соответствующий условию; 0 — такого объекта нет или клетка/карта недоступна.

## Поведение

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet либо объект с допустимым static graphic и флагом IsWet.
- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. IsWaterTile

Проверяет признаки клетки по локальным данным карты.

AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet либо объект с допустимым static graphic и флагом IsWet.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `IsWaterTile`.

#### 2. IsWaterTile

AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet либо объект с допустимым static graphic и флагом IsWet.

Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsWaterTile`.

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
    UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()))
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
    # AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet
    # либо объект с допустимым static graphic и флагом IsWet.

    # AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet либо объект с допустимым static graphic и флагом IsWet.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsWaterTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- AnyTileAt обходит TNext-цепочку загруженной клетки. Условие IsWaterTile: Land с TileData.IsWet либо объект с допустимым static graphic и флагом IsWet.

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
    Dim before = UO.IsWaterTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsWaterTile(x, y))
End Sub
```

**Разбор параметров и выполнения:**

- Проверка описывает локальные tiledata/фильтры. Она не обещает наличие добываемого ресурса, проходимость, дальность или разрешение сервера на добычу.

---

[ru](API-UO-IsWaterTile) · [en](API-UO-IsWaterTile-en) · [uk](API-UO-IsWaterTile-uk) · [de](API-UO-IsWaterTile-de) · [fr](API-UO-IsWaterTile-fr) · [it](API-UO-IsWaterTile-it) · [es](API-UO-IsWaterTile-es) · [zh-tw](API-UO-IsWaterTile-zh-tw) · [ja](API-UO-IsWaterTile-ja) · [ko](API-UO-IsWaterTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
