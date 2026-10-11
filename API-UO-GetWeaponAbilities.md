# UO.GetWeaponAbilities

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
dynamic UO.GetWeaponAbilities();
```

Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке.

## Параметры

Параметров нет.

## Возвращает

Array положительных Integer ID способностей текущего оружия. Старший флаг 0x80 снят; нулевые значения исключены. Без Player — пустой массив.

## Поведение

- Bridge читает Player.Abilities, применяет ((byte)value & 0x7F), сохраняет положительные ID в исходном порядке. Возвращает доступные ID, а не факт активного режима и не имена.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
