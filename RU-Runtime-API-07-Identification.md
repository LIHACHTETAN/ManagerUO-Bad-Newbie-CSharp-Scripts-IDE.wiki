[Українська](Runtime-API-07-Identification) · [Русский](RU-Runtime-API-07-Identification) · [English](EN-Runtime-API-07-Identification) · [Deutsch](DE-Runtime-API-07-Identification) · [Français](FR-Runtime-API-07-Identification) · [Italiano](IT-Runtime-API-07-Identification) · [Español](ES-Runtime-API-07-Identification) · [繁體中文](ZH-TW-Runtime-API-07-Identification) · [日本語](JA-Runtime-API-07-Identification) · [한국어](KO-Runtime-API-07-Identification)

# Runtime API — Идентификация

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-charactertitle"></a>
### [UO.CharacterTitle](RU-UO-Topic-character#uo-charactertitle)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-charname"></a>
### [UO.CharName](RU-UO-Topic-character#uo-charname)

[Персонаж](RU-UO-Topic-character)

Возвращает имя текущего персонажа.

<a id="api-uo-chartitle"></a>
### [UO.CharTitle](RU-UO-Topic-character#uo-chartitle)

[Персонаж](RU-UO-Topic-character)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getrace"></a>
### [UO.GetRace](RU-UO-Topic-character-Part-2#uo-getrace)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getsex"></a>
### [UO.GetSex](RU-UO-Topic-character-Part-2#uo-getsex)

[Персонаж](RU-UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-info"></a>
### [UO.Info](RU-UO-Topic-diagnostics-introspection#uo-info)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Без аргумента включает локальный прицел для выбора загруженного предмета или персонажа. После выбора открывает окно C# Object Information и выводит информацию в журнал. Форма Info(serial) сразу выводит текст об указанном объекте в журнал и не открывает инспектор. Если интерактивный выбор недоступен, форма без аргумента использует lasttarget. Для земли и статических тайлов служит InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](RU-UO-Topic-diagnostics-introspection#uo-infocolor)

[Диагностика и самоанализ](RU-UO-Topic-diagnostics-introspection)

Выводит цвет объекта в журнал в шестнадцатеричном виде 0xHHHH. Без аргумента используется lasttarget; возвращаемого значения нет.

<a id="api-uo-race"></a>
### [UO.Race](RU-UO-Topic-character-Part-3#uo-race)

[Персонаж](RU-UO-Topic-character)

Возвращает расу персонажа в виде числового значения (из расширенной информации о статусе).

<a id="api-uo-sex"></a>
### [UO.Sex](RU-UO-Topic-character-Part-4#uo-sex)

[Персонаж](RU-UO-Topic-character)

Возвращает значение пола текущего персонажа.
