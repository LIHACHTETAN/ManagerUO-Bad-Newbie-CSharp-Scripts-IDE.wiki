[Українська](Runtime-API-37-Search-Filters) · [Русский](RU-Runtime-API-37-Search-Filters) · [English](EN-Runtime-API-37-Search-Filters) · [Deutsch](DE-Runtime-API-37-Search-Filters) · [Français](FR-Runtime-API-37-Search-Filters) · [Italiano](IT-Runtime-API-37-Search-Filters) · [Español](ES-Runtime-API-37-Search-Filters) · [繁體中文](ZH-TW-Runtime-API-37-Search-Filters) · [日本語](JA-Runtime-API-37-Search-Filters) · [한국어](KO-Runtime-API-37-Search-Filters)

# Runtime API — Фільтри пошуку

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-addchatuserignore"></a>
### [UO.AddChatUserIgnore](UO-Topic-speech-chat#uo-addchatuserignore)

[Мова та чат](UO-Topic-speech-chat)

Додає ім'я відправника до локального списку фільтрації повідомлень журналу. Фільтр діє у цьому клієнті і не надсилає запит на сервер.


<a id="api-uo-addgumpignorebyid"></a>
### [UO.AddGumpIgnoreByID](UO-Topic-gumps#uo-addgumpignorebyid)

[Вікна Gump](UO-Topic-gumps)

Додає числовий ID gump у локальний список винятків, що використовується `UO.GetGumpInfo`.


<a id="api-uo-addgumpignorebyserial"></a>
### [UO.AddGumpIgnoreBySerial](UO-Topic-gumps#uo-addgumpignorebyserial)

[Вікна Gump](UO-Topic-gumps)

Додає serial gump до локального списку винятків, що використовується `UO.GetGumpInfo`.


<a id="api-uo-addignorelist"></a>
### [UO.AddIgnoreList](UO-Topic-search#uo-addignorelist)

[Пошук](UO-Topic-search)

Готує іменований набір речей, які треба пропускати під час пошуку: наприклад, не підбирати золото або не вибирати речі певного кольору. Правило задається за type і hue, тому поширюється на всі відповідні об’єкти, включно з тими, що з’являться пізніше. Після налаштування ввімкніть набір через SelectIgnoreList.


<a id="api-uo-addjournalignore"></a>
### [UO.AddJournalIgnore](UO-Topic-journal#uo-addjournalignore)

[Journal](UO-Topic-journal)

Додає локальний фільтр для записів ігрового журналу ClassicUO.


<a id="api-uo-clearchatuserignore"></a>
### [UO.ClearChatUserIgnore](UO-Topic-speech-chat#uo-clearchatuserignore)

[Мова та чат](UO-Topic-speech-chat)

Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.


<a id="api-uo-cleargumpsignore"></a>
### [UO.ClearGumpsIgnore](UO-Topic-gumps#uo-cleargumpsignore)

[Вікна Gump](UO-Topic-gumps)

Очищає обидва набори ігнорованих gump ID і gump serial runtime.


<a id="api-uo-clearignorelist"></a>
### [UO.ClearIgnoreList](UO-Topic-search#uo-clearignorelist)

[Пошук](UO-Topic-search)

Скидає винятки пошуку. З ім'ям лише один набір type/hue. Без аргументів — усі іменовані набори та всі serial, додані через Ignore. Корисно розпочати нове сортування із чистими правилами.


<a id="api-uo-clearjournalignore"></a>
### [UO.ClearJournalIgnore](UO-Topic-journal#uo-clearjournalignore)

[Journal](UO-Topic-journal)

Видаляє всі текстові фільтри JournalManager.


<a id="api-uo-deleteignorelist"></a>
### [UO.DeleteIgnoreList](UO-Topic-search#uo-deleteignorelist)

[Пошук](UO-Topic-search)

Видаляє весь іменований фільтр чи вибрані правила усередині нього. Використовуйте, коли певний type або hue знову потрібно допускати до пошуку, зберігши решту винятків.


<a id="api-uo-getignorelist"></a>
### [UO.GetIgnoreList](UO-Topic-search-Part-2#uo-getignorelist)

[Пошук](UO-Topic-search)

Показує конкретні ID, додані у serial-фільтр через Ignore. Допомагає перевірити, які вже оброблені предмети виключено із повторного пошуку. Іменовані правила type/hue з AddIgnoreList до цього масиву не входять.


<a id="api-uo-ignore"></a>
### [UO.Ignore](UO-Topic-search-Part-2#uo-ignore)

[Пошук](UO-Topic-search)

Додає або видаляє serial у звичайному списку ігнорування пошуку.


<a id="api-uo-ignoreoff"></a>
### [UO.IgnoreOff](UO-Topic-search-Part-2#uo-ignoreoff)

[Пошук](UO-Topic-search)

Забирає один serial зі звичайного списку ігнорування.


<a id="api-uo-ignorereset"></a>
### [UO.IgnoreReset](UO-Topic-search-Part-2#uo-ignorereset)

[Пошук](UO-Topic-search)

Очищає звичайний список ігнорованих serial.


<a id="api-uo-selectignorelist"></a>
### [UO.SelectIgnoreList](UO-Topic-search-Part-2#uo-selectignorelist)

[Пошук](UO-Topic-search)

Перемикає активний іменований пошуковий фільтр. Корисно змінювати набір винятків між видобутком, сортуванням та вибором мети без видалення збережених правил. Сам пошук ця команда не виконує.
