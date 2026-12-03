[Українська](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/Runtime-Helpers-EnhancedMap) · [English](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/EN-Runtime-Helpers-EnhancedMap) · [Deutsch](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/DE-Runtime-Helpers-EnhancedMap) · [Français](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/FR-Runtime-Helpers-EnhancedMap) · [Italiano](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/IT-Runtime-Helpers-EnhancedMap) · [Español](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ES-Runtime-Helpers-EnhancedMap) · [繁體中文](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ZH-TW-Runtime-Helpers-EnhancedMap) · [日本語](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/JA-Runtime-Helpers-EnhancedMap) · [한국어](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/KO-Runtime-Helpers-EnhancedMap) · [Русский](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/RU-Runtime-Helpers-EnhancedMap)

# Внутренние процедуры Manager и EnhancedMap

Эти процедуры выполняются внутри Manager, Full Client и локальной службы карты. В скриптах .csx используйте публичные команды UO. При отладке проверяйте действие, аргументы и результат на каждом уровне вызова.

В автономном справочнике откройте `Runtime-Call-Flow.md` для цепочки вызовов и `Settings-Enhanced-Map.md` для настроек карты.

[Как читать цепочку вызовов](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/RU-Runtime-Call-Flow)

<a id="map-profile-save"></a>

## `MapRelayProfileStore.SaveAsync`

**Назначение.** Сохраняет профили EnhancedMap, выбор персонажа и изменённый пароль за одну запись настроек.

**Аргументы.** `owner` — идентификатор профиля персонажа, `expectedRevision` — версия открытых настроек, `profiles` — список, `selected` — выбранный профиль, `editedPassword` — новый пароль или `null`, `token` — отмена.

**Результат.** `Task<MapRelayProfilesSnapshot>` возвращает новую версию, выбранный профиль и список без пароля. Ошибка проверки, устаревшая версия или отмена до записи сохраняют доступ к прежнему профилю и паролю.

**Внутренние вызовы.** `Validate` и `EnhancedMapRelayProtocol.Login` проверяют данные. `LockAsync` и `Read` сверяют версию. Хранилище записывает новый пароль, `CommitAsync` заменяет файл, а `DeleteUnneededCredential` после записи удаляет прежний пароль.

<a id="map-request"></a>

## `ManagerForm.HandleMapRelayAsync`

**Назначение.** Принимает действие с панели EnhancedMap и передаёт его сеансу персонажа или локальной службе.

**Аргументы.** `payload` содержит действие и его поля, `requestedBy` указывает окно Manager, а `focusTimestamp` задаёт время получения фокуса.

**Результат.** Запрос состояния возвращает версию профилей и состояние карты. Если `knownProfilesRevision` совпадает, список профилей может быть `null` и панель использует текущий список.

**Внутренние вызовы.** `RelayProfiles.LoadForDisplay` читает профили для отображения. `SaveAsync` сохраняет изменения. `SendRelayAsync` или `OfflineRelay(owner).Handle` передаёт действие, а `AssembleRelayAsync` собирает страницы ответа.

<a id="map-state"></a>

## `MapRelaySession.Observe`

**Назначение.** Фиксирует состояние карты для последовательного чтения его страниц.

**Аргументы.** `request` содержит необязательный `ObservationId` и отдельные смещения участников, меток, сообщений и сигналов. Первая страница начинается со смещений 0.

**Результат.** `SessionMapRelayReply` возвращает страницу, идентификатор наблюдения и общие количества. Следующие запросы используют этот идентификатор для чтения того же снимка.

**Внутренние вызовы.** `sharedProxy.Snapshot` или `BrokerSnapshot` даёт исходное состояние. `Skip` и `Take` выбирают четыре части страницы по заданным смещениям.

<a id="map-broker"></a>

## `SharedMapRelayBroker.RunAsync`

**Назначение.** Поддерживает общее соединение EnhancedMap для локальных клиентов Manager и Full Client.

**Аргументы.** `pipeName` задаёт имя локального канала, `stopping` отменяет работу, `idleTimeout` задаёт ожидание без клиентов, `vaultFactory` предоставляет хранилище учётных данных.

**Результат.** `Task` завершается при остановке службы. Первый ответ в новом канале передаёт полное состояние. Клиент с `AcceptUnchangedState` может получить `State = null` на повторный запрос без команды, если прежнее состояние этого канала совпадает.

**Внутренние вызовы.** `ReadAsync<Request>` читает запрос, `MapRelaySession.Handle` передаёт команду, `BrokerSnapshot` получает состояние, а `WriteAsync<Response>` отправляет ответ.

<a id="map-frame"></a>

## `MapRelayReplyBudget.Fit`

**Назначение.** Укладывает страницу EnhancedMap в лимит IPC и сохраняет позиции для чтения следующих страниц.

**Аргументы.** `reply` содержит состояние EnhancedMap и, для постраничного чтения, `MapRelayPage`.

**Результат.** Возвращает `SessionReply` с кодированными данными размером до 512 КиБ. При необходимости уменьшает части страницы. Если даже минимальная страница слишком велика, возникает `InvalidDataException`, а смещения сохраняются.

**Внутренние вызовы.** `SessionProtocol.PrepareMapReply` сериализует ответ и проверяет его размер. `MeasureFrameSize` помогает определить, какую часть уменьшить. `WriteFrameAsync` может использовать готовые байты в прямом ответе или транспортной оболочке.
