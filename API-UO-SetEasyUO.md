# UO.SetEasyUO

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.SetEasyUO(object? arg0, object? arg1);
```

Записывает строковое значение в Windows registry EasyUO.

## Параметры

- `number` — Integer номер значения, форматируется decimal без *-префикса.
- `value` — Текст через ToString; сохраняется как передан.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- На Windows открывает/создаёт HKCU\Software\EasyUO с правом записи, SetValue(decimalNumber,value,RegistryValueKind.String). На других ОС выводит сообщение и не записывает.
- Это внешняя постоянная запись в registry текущего пользователя, не scoped global runtime и не игровой serial. Ошибки доступа к registry не скрываются этой функцией.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
