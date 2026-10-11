# UO.GetCharsListForShard

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.GetCharsListForShard();
```

Возвращает известные клиенту имена персонажей текущего shard.

## Параметры

Параметров нет.

## Возвращает

Array строк. Нет известных имён и текущего персонажа — пустой массив.

## Поведение

- В менеджерской сессии читается SessionControl.Characters. В standalone сначала используются LastCharacterManager для account/server; если список пуст, читается LoginScene.Characters без пустых имён; затем используется текущий Player.Name как единственный элемент.
- Это локальные известные имена; команда не запрашивает полный список у сервера и не гарантирует свежесть кэша.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
