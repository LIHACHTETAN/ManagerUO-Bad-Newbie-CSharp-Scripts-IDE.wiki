# Runtime API — Линия видимости

**Символов: 2**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-closeclientuiwindow"></a>
### [UO.CloseClientUIWindow](API-UO-CloseClientUIWindow)

[Client UI](UO-Topic-client-ui)

Closes a supported ClassicUO client window matching UIWindowType and ID. The bridge maps 0 to PaperDollGump, 1 to StatusGumpBase, 2 to ProfileGump, and 3 to ContainerGump; unsupported type values match nothing.

<a id="api-uo-closehandle"></a>
### [UO.CloseHandle](API-UO-CloseHandle)

[Client UI](UO-Topic-client-ui)

Закрыть окно клиента Ultima Online.
