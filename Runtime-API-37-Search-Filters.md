# Runtime API — Фильтры поиска

**Версия 51.0.1 · Символов: 16**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-getignorelist"></a>
### [GetIgnoreList](API-GetIgnoreList)

Возвращает текущий список игнорирования (заполняется через Ignore , очищается через IgnoreReset ).

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](API-UO-AddChatUserIgnore)

Добавляет имя мобайла в список игнорируемых в чате.

<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](API-UO-AddGumpIgnoreByID)

Добавляет ID гампа в список игнорируемых.

<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](API-UO-AddGumpIgnoreBySerial)

Добавляет серийный номер гампа в список игнорируемых.

<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](API-UO-AddIgnoreList)

Добавляет свойства предмета для поиска в указанный список.

<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](API-UO-AddJournalIgnore)

Добавляет регистронезависимый текстовый фильтр в JournalManager самого ClassicUO. Утверждение исторической справки, будто фильтр действует только во внешнем Stealth, к этой реализации не относится.

<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](API-UO-ClearChatUserIgnore)

Очищает список игнорируемых имён пользователей для входящих сообщений чата (список, заполненный через AddChatUserIgnore ).

<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](API-UO-ClearGumpsIgnore)

Очищает список игнорируемых гампов, удаляя все записи, добавленные через AddGumpIgnoreByID и AddGumpIgnoreBySerial .

<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](API-UO-ClearIgnoreList)

Очищает указанный набор игнорирования для поиска.

<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](API-UO-ClearJournalIgnore)

Очищает список игнорируемых сообщений журнала, заполненный через AddJournalIgnore .

<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](API-UO-DeleteIgnoreList)

Удаляет указанные свойства из указанного набора игнорирования для поиска.

<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](API-UO-GetIgnoreList)

Возвращает текущий список игнорирования (заполняется через Ignore , очищается через IgnoreReset ).

<a id="api-uo-ignore"></a>
### [UO.Ignore](API-UO-Ignore)

Добавляет указанный объект в список игнорирования.

<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](API-UO-IgnoreOff)

Удаляет указанный объект из списка игнорирования, делая его снова видимым для операций поиска.

<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](API-UO-IgnoreReset)

Очищает весь список игнорирования, делая все ранее игнорируемые объекты снова видимыми для операций поиска.

<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](API-UO-SelectIgnoreList)

Выбирает указанный список игнорирования для последующего использования в поисковых функциях.
