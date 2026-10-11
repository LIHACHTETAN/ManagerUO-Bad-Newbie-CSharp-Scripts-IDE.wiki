# UO.ReqProfile

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? arg0);
```

Печатает известный profile-текст персонажа.

## Параметры

- `mobile` — Необязательный serial/алиас. Без аргумента — "lasttarget". Это не локальный профиль настроек ClassicUO.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает GetProfile, затем SystemMessage. Bridge.GetProfile отправляет RequestProfile, затем до 3 секунд проверяет CharacterPanels.Profile.CurrentText с паузами 25 ms. Уже имеющийся текст может вернуться сразу; при timeout выводит сообщение и даёт пустую строку. Эта команда печатает текст, но не возвращает его.
- Для значения String используйте UO.GetProfile. Наличие текста не является доказательством успешного переименования или статуса персонажа.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
