# UO.GetGraphic

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? arg0);
```

Читает graphic предмета или body персонажа и возвращает его в шестнадцатеричном тексте.

## Параметры

- `id` — Serial конкретного объекта либо разрешаемый алиас, например "self", "backpack", "lasttarget" или имя, сохранённое AddObject. Graphic/type сюда не передаётся. В форме без аргументов используется self.

## Возвращает

String вида "0x0EED" — графический type/body объекта. Это не уникальный ID/serial. Для неизвестного объекта bridge возвращает graphic 0, который форматируется как "0x0000". Команда не возвращает true/false.

## Поведение

- Команда читает локальные данные клиента. Она не посылает target и не меняет объект на сервере.
- Число 0 может быть допустимым значением данных. Отсутствие объекта проверяйте Exists(serial), а не только значением его свойства.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
