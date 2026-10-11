# UO.UOSay

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.UOSay(object? arg0);
```

Отправляет обычную речь персонажа серверу: например, обращение к банкиру или команду питомцу.

## Параметры


## Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; результат нельзя проверять как true/false, serial или количество. Окончание вызова не подтверждает ответ сервера.

## Поведение

- Для версии протокола 2.0.0 и новее клиент отправляет Unicode speech; для более старой — ASCII speech. Имя SayU не принуждает старый протокол к Unicode. Без явного цвета берётся SpeechHue профиля; 0xFFFF в UO.UOSayColor также выбирает этот цвет. Текст на сервер отправляется, но скрипт не выполняет его как код.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
