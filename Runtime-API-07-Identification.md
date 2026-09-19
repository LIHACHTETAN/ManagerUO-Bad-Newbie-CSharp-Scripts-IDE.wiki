# Runtime API — Идентификация

**Символов: 9**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-charactertitle"></a>
### [UO.CharacterTitle](API-UO-CharacterTitle)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-charname"></a>
### [UO.CharName](API-UO-CharName)

[Character](UO-Topic-character)

Возвращает имя текущего персонажа.

<a id="api-uo-chartitle"></a>
### [UO.CharTitle](API-UO-CharTitle)

[Character](UO-Topic-character)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getrace"></a>
### [UO.GetRace](API-UO-GetRace)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getsex"></a>
### [UO.GetSex](API-UO-GetSex)

[Character](UO-Topic-character)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-info"></a>
### [UO.Info](API-UO-Info)

[Diagnostics & Introspection](UO-Topic-diagnostics-introspection)

Без аргумента включает локальный прицел для выбора загруженного предмета или персонажа. После выбора открывает окно Basic Object Information и выводит информацию в журнал. Форма Info(serial) сразу выводит текст об указанном объекте в журнал и не открывает инспектор. Если интерактивный выбор недоступен, форма без аргумента использует lasttarget. Для земли и статических тайлов служит InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](API-UO-InfoColor)

[Diagnostics & Introspection](UO-Topic-diagnostics-introspection)

Выводит цвет объекта в журнал в шестнадцатеричном виде 0xHHHH. Без аргумента используется lasttarget; возвращаемого значения нет.

<a id="api-uo-race"></a>
### [UO.Race](API-UO-Race)

[Character](UO-Topic-character)

Возвращает расу персонажа в виде числового значения (из расширенной информации о статусе).

<a id="api-uo-sex"></a>
### [UO.Sex](API-UO-Sex)

[Character](UO-Topic-character)

Возвращает значение пола текущего персонажа.
