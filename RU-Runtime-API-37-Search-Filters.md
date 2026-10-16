[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# Runtime API — Фильтры поиска

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](RU-UO-Topic-speech-chat#uo-addchatuserignore)

[Речь и чат](RU-UO-Topic-speech-chat)

Добавляет имя отправителя в локальный список фильтрации сообщений журнала. Фильтр действует в этом клиенте и не отправляет запрос на сервер.


<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](RU-UO-Topic-gumps#uo-addgumpignorebyid)

[Окна Gump](RU-UO-Topic-gumps)

Добавляет числовой ID gump в локальный список исключений, используемый `UO.GetGumpInfo`.


<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](RU-UO-Topic-gumps#uo-addgumpignorebyserial)

[Окна Gump](RU-UO-Topic-gumps)

Добавляет serial gump в локальный список исключений, используемый `UO.GetGumpInfo`.


<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](RU-UO-Topic-search#uo-addignorelist)

[Поиск](RU-UO-Topic-search)

Готовит именованный набор вещей, которые следует пропускать при поиске: например, не подбирать золото либо не выбирать вещи определённого цвета. Правило задаётся по type и hue, поэтому распространяется на все подходящие объекты, включая появившиеся позднее. После настройки включите набор через SelectIgnoreList.


<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](RU-UO-Topic-journal#uo-addjournalignore)

[Journal](RU-UO-Topic-journal)

Добавляет локальный текстовый фильтр для записей игрового журнала ClassicUO.


<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](RU-UO-Topic-speech-chat#uo-clearchatuserignore)

[Речь и чат](RU-UO-Topic-speech-chat)

Удаляет все регистронезависимые фильтры имён отправителей JournalManager.


<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](RU-UO-Topic-gumps#uo-cleargumpsignore)

[Окна Gump](RU-UO-Topic-gumps)

Очищает оба набора игнорируемых gump ID и gump serial runtime.


<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](RU-UO-Topic-search#uo-clearignorelist)

[Поиск](RU-UO-Topic-search)

Сбрасывает исключения поиска. С именем — только один набор type/hue. Без аргументов — все именованные наборы и все serial, добавленные через Ignore. Полезно начать новую сортировку с чистыми правилами.


<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](RU-UO-Topic-journal#uo-clearjournalignore)

[Journal](RU-UO-Topic-journal)

Удаляет все текстовые фильтры JournalManager.


<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](RU-UO-Topic-search#uo-deleteignorelist)

[Поиск](RU-UO-Topic-search)

Удаляет весь именованный фильтр либо выбранные правила внутри него. Используйте, когда определённый type или hue снова нужно допускать к поиску, сохранив остальные исключения.


<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](RU-UO-Topic-search-Part-2#uo-getignorelist)

[Поиск](RU-UO-Topic-search)

Показывает конкретные ID, добавленные в serial-фильтр через Ignore. Помогает проверить, какие уже обработанные предметы исключены из повторного поиска. Именованные правила type/hue из AddIgnoreList в этот массив не входят.


<a id="api-uo-ignore"></a>
### [UO.Ignore](RU-UO-Topic-search-Part-2#uo-ignore)

[Поиск](RU-UO-Topic-search)

Добавляет или удаляет serial в обычном списке игнорирования поиска.


<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](RU-UO-Topic-search-Part-2#uo-ignoreoff)

[Поиск](RU-UO-Topic-search)

Убирает один serial из обычного списка игнорирования.


<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](RU-UO-Topic-search-Part-2#uo-ignorereset)

[Поиск](RU-UO-Topic-search)

Очищает обычный список игнорируемых serial.


<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](RU-UO-Topic-search-Part-2#uo-selectignorelist)

[Поиск](RU-UO-Topic-search)

Переключает активный именованный фильтр поиска. Полезно менять набор исключений между добычей, сортировкой и выбором цели без удаления сохранённых правил. Сам поиск эта команда не выполняет.
