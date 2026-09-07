# Runtime API — Идентификация

**Версия 51.0.1 · Символов: 16**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-charactertitle"></a>
### [CharacterTitle](API-CharacterTitle)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-charname"></a>
### [CharName](API-CharName)

Возвращает имя текущего персонажа.

<a id="api-chartitle"></a>
### [CharTitle](API-CharTitle)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-getrace"></a>
### [GetRace](API-GetRace)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getsex"></a>
### [GetSex](API-GetSex)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-race"></a>
### [Race](API-Race)

Возвращает расу персонажа в виде числового значения (из расширенной информации о статусе).

<a id="api-sex"></a>
### [Sex](API-Sex)

Возвращает значение пола текущего персонажа.

<a id="api-uo-charactertitle"></a>
### [UO.CharacterTitle](API-UO-CharacterTitle)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-charname"></a>
### [UO.CharName](API-UO-CharName)

Возвращает имя текущего персонажа.

<a id="api-uo-chartitle"></a>
### [UO.CharTitle](API-UO-CharTitle)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getrace"></a>
### [UO.GetRace](API-UO-GetRace)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getsex"></a>
### [UO.GetSex](API-UO-GetSex)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-info"></a>
### [UO.Info](API-UO-Info)

Без аргумента включает локальный прицел для выбора загруженного предмета или персонажа. После выбора открывает окно Yoko Object Information и выводит информацию в журнал. Форма Info(serial) сразу выводит текст об указанном объекте в журнал и не открывает инспектор. Если интерактивный выбор недоступен, форма без аргумента использует lasttarget. Для земли и статических тайлов служит InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](API-UO-InfoColor)

Выводит цвет объекта в журнал в шестнадцатеричном виде 0xHHHH. Без аргумента используется lasttarget; возвращаемого значения нет.

<a id="api-uo-race"></a>
### [UO.Race](API-UO-Race)

Возвращает расу персонажа в виде числового значения (из расширенной информации о статусе).

<a id="api-uo-sex"></a>
### [UO.Sex](API-UO-Sex)

Возвращает значение пола текущего персонажа.
