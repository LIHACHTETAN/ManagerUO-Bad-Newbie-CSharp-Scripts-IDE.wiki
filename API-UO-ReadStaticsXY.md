# UO.ReadStaticsXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает плоские static-записи текущей карты в клетке.

## Точный синтаксис

```text
UO.ReadStaticsXY(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Параметры

- `X` — Integer мировые координаты клетки.
- `Y` — Integer мировые координаты клетки.
- `WorldNum` — Integer номер текущей карты. Другая карта не подгружается и даёт пустой массив.

## Возвращает

Array Integer, тройки [graphic, Z, hue, graphic, Z, hue, ...]. Отсутствие карты/несовпадение WorldNum — пустой массив.

## Поведение

- Bridge.GetStaticTiles включает Static, Multi и Item из TNext-цепочки клетки; Land исключён. Это не Pascal-запись и не массив вложенных трёхэлементных записей.
- Количество записей = GetArrayLength(result)/3. Читаются только загруженные данные; нет запросов неизвестной геометрии серверу.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Читает плоские static-записи текущей карты в клетке.

Bridge.GetStaticTiles включает Static, Multi и Item из TNext-цепочки клетки; Land исключён. Это не Pascal-запись и не массив вложенных трёхэлементных записей.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Bridge.GetStaticTiles включает Static, Multi и Item из TNext-цепочки клетки; Land исключён. Это не Pascal-запись и не массив вложенных трёхэлементных записей.

Array Integer, тройки [graphic, Z, hue, graphic, Z, hue, ...]. Отсутствие карты/несовпадение WorldNum — пустой массив.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetStaticTiles`.

Количество записей = GetArrayLength(result)/3. Читаются только загруженные данные; нет запросов неизвестной геометрии серверу.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает плоские static-записи текущей карты в клетке.
#
# Array Integer, тройки [graphic, Z, hue, graphic, Z, hue, ...]. Отсутствие карты/несовпадение
# WorldNum — пустой массив.

Sub Main()
    # Читает плоские static-записи текущей карты в клетке.

    # Читает плоские static-записи текущей карты в клетке.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print(UO.GetArrayLength(records) / 3)
End Sub
```

**Разбор параметров и выполнения:**

- Читает плоские static-записи текущей карты в клетке.

### Явный вариант

```vb
# Явный вариант
#
# Читает плоские static-записи текущей карты в клетке.
#
# Array Integer, тройки [graphic, Z, hue, graphic, Z, hue, ...]. Отсутствие карты/несовпадение
# WorldNum — пустой массив.

Sub Main()
    # Bridge.GetStaticTiles включает Static, Multi и Item из TNext-цепочки клетки; Land исключён.
    # Это не Pascal-запись и не массив вложенных трёхэлементных записей.

    # Bridge.GetStaticTiles включает Static, Multi и Item из TNext-цепочки клетки; Land исключён. Это не Pascal-запись и не массив вложенных трёхэлементных записей.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    If UO.GetArrayLength(records) >= 3 Then
        UO.Print(records[0])
        UO.Print(records[1])
        UO.Print(records[2])
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge.GetStaticTiles включает Static, Multi и Item из TNext-цепочки клетки; Land исключён. Это не Pascal-запись и не массив вложенных трёхэлементных записей.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает плоские static-записи текущей карты в клетке.
#
# Array Integer, тройки [graphic, Z, hue, graphic, Z, hue, ...]. Отсутствие карты/несовпадение
# WorldNum — пустой массив.

Sub Main()
    # Количество записей = GetArrayLength(result)/3. Читаются только загруженные данные; нет
    # запросов неизвестной геометрии серверу.

    # Количество записей = GetArrayLength(result)/3. Читаются только загруженные данные; нет запросов неизвестной геометрии серверу.
    Dim map = UO.WorldNum()
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map)
    Dim i = 0
    While i + 2 < UO.GetArrayLength(records)
        UO.Print(STR(records[i]) & " " & STR(records[i + 1]) & " " & STR(records[i + 2]))
        i = i + 3
    Wend
End Sub
```

**Разбор параметров и выполнения:**

- Количество записей = GetArrayLength(result)/3. Читаются только загруженные данные; нет запросов неизвестной геометрии серверу.

---

[ru](API-UO-ReadStaticsXY) · [en](API-UO-ReadStaticsXY-en) · [uk](API-UO-ReadStaticsXY-uk) · [de](API-UO-ReadStaticsXY-de) · [fr](API-UO-ReadStaticsXY-fr) · [it](API-UO-ReadStaticsXY-it) · [es](API-UO-ReadStaticsXY-es) · [zh-tw](API-UO-ReadStaticsXY-zh-tw) · [ja](API-UO-ReadStaticsXY-ja) · [ko](API-UO-ReadStaticsXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
