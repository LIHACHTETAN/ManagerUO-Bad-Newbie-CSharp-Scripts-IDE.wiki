[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Команды Info возвращают данные скрипту. При открытом игровом окне они дополнительно показывают таблицу: имя поля слева, значение справа, разделители, выделение, Ctrl+C и прокрутка. Без графического клиента таблица не создаётся. Показываются все сведения, доступные клиенту; скрытые данные сервера недоступны.

Info описывает предмет или персонажа; InfoTile — землю или статику; InfoGump — выбранное серверное окно; InfoGumps — все активные серверные окна. Без аргументов Info и InfoTile вызывают target в графическом клиенте. Без окна передавайте явный serial или координаты; строка безаргументной формы сообщает о target и не является результатом выбора.

Hide скрывает загруженный объект только в этом клиенте. Команда не использует навык Hiding. Собственного персонажа скрывать нельзя. Без параметров появляется target; serial скрывает объект напрямую; type и координаты выбирают соответствующий объект.

Mount и Dismount отправляют протокольный запрос использования объекта без ручного двойного клика и без превращения действия в атаку в war mode. Результат int — текущий serial предмета слоя Mount, а не признак успеха. Ответ сервера асинхронен: после Mount результат ещё может быть 0, а Dismount может вернуть serial до подтверждения снятия. Проверяйте ObjAtLayer("Mount") после ответа сервера.

SetGlobal и GetGlobal используют одно пространство для всех скриптов и профилей, включая разные процессы Full Client и Client. Значения хранятся как строки; отсутствующий ключ возвращает "N/A". Регистр ключа учитывается. Формы с region используют пару region/name. Файл Manager/Game Manager/CSharp/globals.json читается заново под межпроцессной блокировкой; перезапуск сохраняет значения. Shared-формы — явные синонимы этого же хранилища.

Префикс настраивается в C# Scripts IDE. В примерах # обозначает выбранный префикс. Параметры разделяются пробелами; кавычки сохраняют текст одним параметром. id означает serial, type — graphic. xy x y [z] выбирает первый загруженный объект в точке; type без координат — первый найденный объект этого типа. У InfoTile третий аргумент формы (x,y,map) — карта, а не Z.

InfoGump() и чат InfoGump last / Info Gump Last Gump читают последнее активное серверное окно. Явный ID выбирает конкретное окно. Инспектор не становится последним серверным gump. InfoGumps возвращает список и показывает его таблицу, если игровое окно открыто.

- [UO.Info](RU-API-UO-Info)
- [UO.InfoTile](RU-API-UO-InfoTile)
- [UO.InfoGump](RU-API-UO-InfoGump)
- [UO.InfoGumps](RU-API-UO-InfoGumps)
- [UO.InfoColor](RU-API-UO-InfoColor)
- [UO.InfoFindList](RU-API-UO-InfoFindList)
- [UO.Hide](RU-API-UO-Hide)
- [UO.Mount](RU-API-UO-Mount)
- [UO.Dismount](RU-API-UO-Dismount)
- [UO.SetGlobal](RU-API-UO-SetGlobal)
- [UO.GetGlobal](RU-API-UO-GetGlobal)
- [UO.SetGlobalShared](RU-API-UO-SetGlobalShared)
- [UO.GetGlobalShared](RU-API-UO-GetGlobalShared)
