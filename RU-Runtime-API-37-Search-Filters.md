[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# Runtime API — Фильтры поиска

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](RU-UO-Topic-speech-chat#uo-addchatuserignore)

[Речь и чат](RU-UO-Topic-speech-chat)

Добавляет имя мобайла в список игнорируемых в чате.

<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](RU-UO-Topic-gumps#uo-addgumpignorebyid)

[Окна Gump](RU-UO-Topic-gumps)

Добавляет ID гампа в список игнорируемых.

<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](RU-UO-Topic-gumps#uo-addgumpignorebyserial)

[Окна Gump](RU-UO-Topic-gumps)

Добавляет серийный номер гампа в список игнорируемых.

<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](RU-UO-Topic-search#uo-addignorelist)

[Поиск](RU-UO-Topic-search)

Добавляет свойства предмета для поиска в указанный список.

<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](RU-UO-Topic-journal#uo-addjournalignore)

[Journal](RU-UO-Topic-journal)

Добавляет регистронезависимый текстовый фильтр в JournalManager самого ClassicUO.

<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](RU-UO-Topic-speech-chat#uo-clearchatuserignore)

[Речь и чат](RU-UO-Topic-speech-chat)

Очищает список игнорируемых имён пользователей для входящих сообщений чата (список, заполненный через AddChatUserIgnore ).

<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](RU-UO-Topic-gumps#uo-cleargumpsignore)

[Окна Gump](RU-UO-Topic-gumps)

Очищает список игнорируемых гампов, удаляя все записи, добавленные через AddGumpIgnoreByID и AddGumpIgnoreBySerial .

<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](RU-UO-Topic-search#uo-clearignorelist)

[Поиск](RU-UO-Topic-search)

Очищает указанный набор игнорирования для поиска.

<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](RU-UO-Topic-journal#uo-clearjournalignore)

[Journal](RU-UO-Topic-journal)

Очищает список игнорируемых сообщений журнала, заполненный через AddJournalIgnore .

<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](RU-UO-Topic-search#uo-deleteignorelist)

[Поиск](RU-UO-Topic-search)

Удаляет указанные свойства из указанного набора игнорирования для поиска.

<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](RU-UO-Topic-search-Part-2#uo-getignorelist)

[Поиск](RU-UO-Topic-search)

Возвращает текущий список игнорирования (заполняется через Ignore , очищается через IgnoreReset ).

<a id="api-uo-ignore"></a>
### [UO.Ignore](RU-UO-Topic-search-Part-2#uo-ignore)

[Поиск](RU-UO-Topic-search)

Добавляет указанный объект в список игнорирования.

<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](RU-UO-Topic-search-Part-2#uo-ignoreoff)

[Поиск](RU-UO-Topic-search)

Удаляет указанный объект из списка игнорирования, делая его снова видимым для операций поиска.

<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](RU-UO-Topic-search-Part-2#uo-ignorereset)

[Поиск](RU-UO-Topic-search)

Очищает весь список игнорирования, делая все ранее игнорируемые объекты снова видимыми для операций поиска.

<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](RU-UO-Topic-search-Part-2#uo-selectignorelist)

[Поиск](RU-UO-Topic-search)

Выбирает указанный список игнорирования для последующего использования в поисковых функциях.
