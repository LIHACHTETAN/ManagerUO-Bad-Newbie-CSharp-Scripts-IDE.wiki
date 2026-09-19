# Conversion & Compatibility

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Преобразования чисел, serial и старых форматов скриптов. Совместимое имя может иметь ограничения или явно запрещённую операцию — это указано в карточке.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Hex / Integer | [UO.Hex2Int](API-UO-Hex2Int) · [UO.Int2Hex](API-UO-Int2Hex) |
| EUO ↔ Injection | [UO.EUO2ID](API-UO-EUO2ID) · [UO.EUO2Type](API-UO-EUO2Type) · [UO.EUO2Inj](API-UO-EUO2Inj) · [UO.Inj2EUO](API-UO-Inj2EUO) |
| EasyUO | [UO.GetEasyUO](API-UO-GetEasyUO) · [UO.SetEasyUO](API-UO-SetEasyUO) |
| Type Conversion | [CBool](API-CBool) · [CInt](API-CInt) · [CLng](API-CLng) · [CSng](API-CSng) · [CDbl](API-CDbl) · [CStr](API-CStr) |


<a id="все-команды-темы"></a>
## Все команды темы


### Conversion


[UO.Hex2Int](API-UO-Hex2Int) · [UO.Int2Hex](API-UO-Int2Hex) · [UO.ScanInt](API-UO-ScanInt) · [UO.EUO2ID](API-UO-EUO2ID) · [UO.EUO2Inj](API-UO-EUO2Inj) · [UO.EUO2Type](API-UO-EUO2Type) · [UO.Inj2EUO](API-UO-Inj2EUO)


### Compatibility Limits


[UO.BoxHack](API-UO-BoxHack) · [UO.ShutdownWindows](API-UO-ShutdownWindows)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.Int2Hex

[Полная карточка: параметры, возврат и разбор](API-UO-Int2Hex)

```vb
SUB Main()
    VAR result = UO.Int2Hex(0)
END SUB
```

### UO.EUO2ID

[Полная карточка: параметры, возврат и разбор](API-UO-EUO2ID)

```vb
SUB Main()
    VAR result = UO.EUO2ID(1)
    UO.Print(CStr(result))
END SUB
```
