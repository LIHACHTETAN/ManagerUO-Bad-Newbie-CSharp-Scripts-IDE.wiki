[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Режим вызова определяет результат: команда из графического чата или привязанная команда открывает таблицу с полями, значениями, Ctrl+C и прокруткой. Обычный C#-скрипт получает строку данных без окон и прицела, даже при открытом игровом окне. Доступны только известные клиенту данные.

В графическом чате Info и InfoTile без аргументов включают прицел. В скрипте Info() читает последнюю объектную цель или своего персонажа, а InfoTile() — землю под персонажем. Явные serial, type и координаты читают выбранный объект или тайл. Третий аргумент InfoTile(x,y,map) — номер карты.

Hide скрывает загруженный объект локально и не использует Hiding. Resend/Resync сбрасывает это скрытие и восстанавливает прежнее состояние отображения загруженных объектов, в том числе после повторного Hide. Данные объекта не удаляются; серверный Hidden не изменяется.

Mount и Dismount отправляют протокольный запрос использования объекта без ручного двойного клика и без превращения действия в атаку в war mode. Результат int — текущий serial предмета слоя Mount, а не признак успеха. Ответ сервера асинхронен: после Mount результат ещё может быть 0, а Dismount может вернуть serial до подтверждения снятия. Проверяйте ObjAtLayer("Mount") после ответа сервера.

`UO.SetGlobal` и `UO.GetGlobal` используют общее пространство для всех скриптов и профилей одной переносной установки, включая онлайн-сеансы Manager/Full Client/Client и офлайн IDE. Локальные переменные, поля и константы C# остаются в своей области и запуске; они не становятся общими ключами автоматически. Значения хранилища — строки; отсутствующий ключ возвращает `"N/A"`. Регистр ключа учитывается; формы с `region` используют пару `region/name`. Общий файл `Manager/Game Manager/CSharp/globals.json` перечитывается под межпроцессной блокировкой и сохраняется после перезапуска. Формы Shared — явные синонимы того же хранилища. Просмотр `Globals` обновляет общие значения независимо от запуска скрипта, также в офлайн IDE.

Полный пример `shared-status.csx` записывает общий ключ и читает его обратно. Переменная `status` принадлежит этому C#-коду; ключ `manual.example.status` доступен другим скриптам и профилям.

~~~csharp
string status = "ready";
UO.SetGlobal("manual.example.status", status);
UO.Print(UO.GetGlobal("manual.example.status"));
~~~

Префикс настраивается в C# Scripts IDE. В примерах # обозначает выбранный префикс. Параметры разделяются пробелами; кавычки сохраняют текст одним параметром. id означает serial, type — graphic. xy x y [z] выбирает первый загруженный объект в точке; type без координат — первый найденный объект этого типа. У InfoTile третий аргумент формы (x,y,map) — карта, а не Z.

InfoGump() читает последнее активное окно: серверный диалог либо локальное окно клиента. Можно передать ID или индекс; last, LastGump и Last Gump означают последнее окно. InfoGumps возвращает список. Окна самого инспектора исключены. Таблица открывается только для графической команды.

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
