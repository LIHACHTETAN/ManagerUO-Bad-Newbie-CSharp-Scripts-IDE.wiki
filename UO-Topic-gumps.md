# Gumps

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Чтение серверных окон и отправка ответов: кнопки, флажки, переключатели и поля. ID окна, serial владельца и индекс открытого окна не взаимозаменяемы.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| GetGump | [UO.GetGump](API-UO-GetGump) |
| GetGumpInfo | [UO.GetGumpInfo](API-UO-GetGumpInfo) |
| Gump ID / Serial | [UO.GetGumpID](API-UO-GetGumpID) · [UO.GetGumpSerial](API-UO-GetGumpSerial) |
| Text Lines | [UO.GetGumpTextLines](API-UO-GetGumpTextLines) · [UO.GetGumpFullLines](API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](API-UO-GetGumpShortLines) |
| Buttons | [UO.GetGumpButtonsDescription](API-UO-GetGumpButtonsDescription) · [UO.NumGumpButton](API-UO-NumGumpButton) |
| CheckBox | [UO.NumGumpCheckBox](API-UO-NumGumpCheckBox) · [UO.GumpAutoCheckBox](API-UO-GumpAutoCheckBox) |
| RadioButton | [UO.NumGumpRadiobutton](API-UO-NumGumpRadiobutton) · [UO.GumpAutoRadiobutton](API-UO-GumpAutoRadiobutton) |
| TextEntry | [UO.NumGumpTextEntry](API-UO-NumGumpTextEntry) · [UO.GumpAutoTextEntry](API-UO-GumpAutoTextEntry) |
| WaitGump | [UO.WaitGump](API-UO-WaitGump) |
| SelectGump | [UO.SelectGump](API-UO-SelectGump) |
| SendGumpSelect | [UO.SendGumpSelect](API-UO-SendGumpSelect) |
| Ignore Gumps | [UO.AddGumpIgnoreByID](API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](API-UO-ClearGumpsIgnore) |
| Close Gump | [UO.IsGumpCanBeClosed](API-UO-IsGumpCanBeClosed) · [UO.CloseClientGump](API-UO-CloseClientGump) · [UO.CancelGump](API-UO-CancelGump) |


<a id="все-команды-темы"></a>
## Все команды темы


### Gump Information


[UO.GetGump](API-UO-GetGump) · [UO.GetGumpID](API-UO-GetGumpID) · [UO.GetGumpSerial](API-UO-GetGumpSerial) · [UO.GetGumpCount](API-UO-GetGumpCount) · [UO.GetGumpsCount](API-UO-GetGumpsCount) · [UO.GetGumpInfo](API-UO-GetGumpInfo) · [UO.GetGumpButtonsDescription](API-UO-GetGumpButtonsDescription) · [UO.GetGumpFullLines](API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](API-UO-GetGumpShortLines) · [UO.GetGumpTextLines](API-UO-GetGumpTextLines) · [UO.GumpObject](API-UO-GumpObject) · [UO.LastGump](API-UO-LastGump) · [UO.IsGump](API-UO-IsGump) · [UO.GumpExists](API-UO-GumpExists) · [UO.IsGumpCanBeClosed](API-UO-IsGumpCanBeClosed)


### Responses


[UO.NumGumpButton](API-UO-NumGumpButton) · [UO.NumGumpCheckBox](API-UO-NumGumpCheckBox) · [UO.NumGumpRadiobutton](API-UO-NumGumpRadiobutton) · [UO.NumGumpTextEntry](API-UO-NumGumpTextEntry) · [UO.GumpAutoCheckBox](API-UO-GumpAutoCheckBox) · [UO.GumpAutoRadiobutton](API-UO-GumpAutoRadiobutton) · [UO.GumpAutoTextEntry](API-UO-GumpAutoTextEntry) · [UO.WaitGump](API-UO-WaitGump) · [UO.WaitGumpCheck](API-UO-WaitGumpCheck) · [UO.WaitGumpEntry](API-UO-WaitGumpEntry) · [UO.SelectGump](API-UO-SelectGump) · [UO.SendGumpSelect](API-UO-SendGumpSelect) · [UO.SetGump](API-UO-SetGump)


### Ignore / Close


[UO.AddGumpIgnoreByID](API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](API-UO-ClearGumpsIgnore) · [UO.CancelGump](API-UO-CancelGump) · [UO.CloseClientGump](API-UO-CloseClientGump)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.GetGumpInfo

[Полная карточка: параметры, возврат и разбор](API-UO-GetGumpInfo)

```vb
SUB Main()
    # GumpIndex=0 — первый серверный гамп. Проверка длины защищает доступ к полям отсутствующего
    # окна.
    # info[0] — serial, info[1] — GumpID; оба принадлежат одному снимку.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.Print('Serial=' + Hex(info[0]))
        UO.Print('GumpID=' + Hex(info[1]))
    END IF
END SUB
```

### UO.WaitGump

[Полная карточка: параметры, возврат и разбор](API-UO-WaitGump)

```vb
SUB Main()
    # 100 — ButtonID ответа. WaitGump регистрирует его перед UseObject; дальнейшее выполнение не
    # означает, что сервер уже принял ответ.

    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```
