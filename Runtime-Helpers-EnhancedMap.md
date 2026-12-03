[Українська](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/Runtime-Helpers-EnhancedMap) · [English](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/EN-Runtime-Helpers-EnhancedMap) · [Deutsch](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/DE-Runtime-Helpers-EnhancedMap) · [Français](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/FR-Runtime-Helpers-EnhancedMap) · [Italiano](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/IT-Runtime-Helpers-EnhancedMap) · [Español](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ES-Runtime-Helpers-EnhancedMap) · [繁體中文](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/ZH-TW-Runtime-Helpers-EnhancedMap) · [日本語](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/JA-Runtime-Helpers-EnhancedMap) · [한국어](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/KO-Runtime-Helpers-EnhancedMap) · [Русский](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/RU-Runtime-Helpers-EnhancedMap)

# Внутрішні процедури Manager та EnhancedMap

Ці процедури працюють усередині Manager, Full Client і локального сервісу мапи. У скриптах .csx використовуйте публічні команди UO. Під час налагодження звіряйте дію, аргументи й результат окремо для кожного рівня виклику.

В автономному довіднику відкрийте `Runtime-Call-Flow.md` для схеми викликів і `Settings-Enhanced-Map.md` для налаштувань мапи.

[Як читати ланцюжок викликів](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/wiki/Runtime-Call-Flow)

<a id="map-profile-save"></a>

## `MapRelayProfileStore.SaveAsync`

**Призначення.** Зберігає профілі EnhancedMap, вибір для персонажа та відредагований пароль за один запис налаштувань.

**Аргументи.** `owner` — ідентифікатор профілю персонажа, `expectedRevision` — версія відкритих налаштувань, `profiles` — список, `selected` — вибраний профіль, `editedPassword` — новий пароль або `null`, `token` — скасування.

**Результат.** `Task<MapRelayProfilesSnapshot>` повертає нову версію, вибір і профілі без пароля. Помилка перевірки, застаріла версія або скасування до запису залишають попередній профіль і пароль доступними.

**Внутрішні виклики.** `Validate` і `EnhancedMapRelayProtocol.Login` перевіряють дані. `LockAsync` та `Read` звіряють версію. Сховище записує новий пароль, `CommitAsync` замінює файл, а `DeleteUnneededCredential` прибирає попередній пароль після запису.

<a id="map-request"></a>

## `ManagerForm.HandleMapRelayAsync`

**Призначення.** Приймає дію з панелі EnhancedMap та спрямовує її до сеансу персонажа або локального сервісу.

**Аргументи.** `payload` містить дію та її поля, `requestedBy` указує вікно Manager, а `focusTimestamp` задає час отримання фокуса.

**Результат.** Для запиту стану повертає версію профілів і стан мапи. За збігу `knownProfilesRevision` список профілів може бути `null`, тоді панель зберігає наявний список.

**Внутрішні виклики.** `RelayProfiles.LoadForDisplay` читає профілі для показу. `SaveAsync` зберігає зміни. `SendRelayAsync` або `OfflineRelay(owner).Handle` передає дію, а `AssembleRelayAsync` збирає сторінки відповіді.

<a id="map-state"></a>

## `MapRelaySession.Observe`

**Призначення.** Фіксує стан мапи для послідовного читання його сторінок.

**Аргументи.** `request` містить необов’язковий `ObservationId` та окремі зсуви учасників, позначок, повідомлень і сигналів. Перша сторінка починається зі зсувів 0.

**Результат.** `SessionMapRelayReply` повертає сторінку, ідентифікатор спостереження та загальні кількості. На наступних запитах цей ідентифікатор утримує дані в межах того самого знімка.

**Внутрішні виклики.** `sharedProxy.Snapshot` або `BrokerSnapshot` дає вихідний стан. `Skip` і `Take` відбирають чотири частини сторінки за заданими зсувами.

<a id="map-broker"></a>

## `SharedMapRelayBroker.RunAsync`

**Призначення.** Підтримує спільне EnhancedMap-з’єднання для локальних клієнтів Manager і Full Client.

**Аргументи.** `pipeName` — ім’я локального каналу, `stopping` скасовує роботу, `idleTimeout` задає час без клієнтів, `vaultFactory` надає сховище облікових даних.

**Результат.** `Task` завершується після зупинки сервісу. Перша відповідь у новому каналі повертає повний стан. Для клієнта з `AcceptUnchangedState` відповідь на повторний запит без команди може містити `State = null`, якщо попередній стан цього каналу збігається.

**Внутрішні виклики.** `ReadAsync<Request>` читає запит, `MapRelaySession.Handle` передає команду, `BrokerSnapshot` отримує стан, а `WriteAsync<Response>` надсилає відповідь.

<a id="map-frame"></a>

## `MapRelayReplyBudget.Fit`

**Призначення.** Уміщує сторінку EnhancedMap у ліміт IPC, зберігаючи позиції для дочитування.

**Аргументи.** `reply` містить стан EnhancedMap і, для посторінкового читання, `MapRelayPage`.

**Результат.** Повертає `SessionReply` з кодованими даними в межах 512 КіБ. За потреби зменшує кількість записів на сторінці. Якщо мінімальна сторінка завелика, виникає `InvalidDataException`, а зсуви не просуваються.

**Внутрішні виклики.** `SessionProtocol.PrepareMapReply` серіалізує та перевіряє розмір. `MeasureFrameSize` допомагає визначити, яку частину зменшити. `WriteFrameAsync` може використати підготовлені байти для прямої відповіді або транспортного конверта.
