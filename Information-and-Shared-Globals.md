[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Режим виклику визначає результат: команда з графічного чату або прив’язаної команди відкриває таблицю з полями, значеннями, Ctrl+C та прокруткою. Звичайний C#-скрипт отримує рядок даних без вікон і без прицілу, навіть коли ігрове вікно відкрите. Доступні лише дані, відомі клієнту.

У графічному чаті Info та InfoTile без аргументів вмикають приціл. У скрипті Info() читає останню об’єктну ціль або свого персонажа, а InfoTile() — землю під персонажем. Явні serial, type та координати читають заданий об’єкт або тайл. Третій аргумент InfoTile(x,y,map) — номер карти.

Hide приховує завантажений об’єкт локально і не застосовує Hiding. Resend/Resync скидає це приховування та відновлює попередній стан відображення завантажених об’єктів, також після повторного Hide. Дані об’єкта не видаляються; серверний стан Hidden не змінюється.

Mount і Dismount надсилають протокольний запит використання об’єкта без ручного подвійного кліку та без політики атаки у war mode. Результат int — поточний serial предмета шару Mount, а не прапорець успіху. Відповідь сервера асинхронна: після Mount результат ще може бути 0, а Dismount може повернути serial до підтвердження зняття. Перевіряйте ObjAtLayer("Mount") після відповіді сервера.

`UO.SetGlobal` і `UO.GetGlobal` мають спільний простір для всіх сценаріїв і профілів однієї переносної інсталяції, включно з онлайн-сеансами Manager/Full Client/Client та офлайн IDE. Локальні змінні, поля й константи C# залишаються у своїй області та запуску; вони не стають спільними ключами автоматично. Значення сховища — рядки; відсутній ключ повертає `"N/A"`. Регістр ключа враховується; форми з `region` використовують пару `region/name`. Спільний файл `Manager/Game Manager/CSharp/globals.json` перечитується під міжпроцесним блокуванням і зберігається після перезапуску. Форми Shared є явними синонімами цього самого сховища. Перегляд `Globals` оновлює спільні значення незалежно від запуску сценарію, також в офлайн IDE.

Повний приклад `shared-status.csx` записує спільний ключ і читає його назад. Змінна `status` належить цьому C#-коду; ключ `manual.example.status` доступний іншим сценаріям і профілям.

~~~csharp
string status = "ready";
UO.SetGlobal("manual.example.status", status);
UO.Print(UO.GetGlobal("manual.example.status"));
~~~

Префікс налаштовується в C# Scripts IDE. Нижче # — лише приклад префікса. Параметри відокремлюються пробілами; лапки зберігають текст як один параметр. id означає serial, type означає graphic. xy x y [z] вибирає перший завантажений об’єкт у точці; type без координат — перший знайдений відповідний об’єкт. Для InfoTile третій аргумент форми (x,y,map) — номер карти, а не Z.

InfoGump() читає останнє активне вікно: серверний діалог або локальне вікно клієнта. Можна передати ID чи індекс; last, LastGump та Last Gump означають останнє вікно. InfoGumps повертає список. Самі вікна інспектора не потрапляють до списку. Таблиця відкривається лише для графічної команди.

- [UO.Info](API-UO-Info)
- [UO.InfoTile](API-UO-InfoTile)
- [UO.InfoGump](API-UO-InfoGump)
- [UO.InfoGumps](API-UO-InfoGumps)
- [UO.InfoColor](API-UO-InfoColor)
- [UO.InfoFindList](API-UO-InfoFindList)
- [UO.Hide](API-UO-Hide)
- [UO.Mount](API-UO-Mount)
- [UO.Dismount](API-UO-Dismount)
- [UO.SetGlobal](API-UO-SetGlobal)
- [UO.GetGlobal](API-UO-GetGlobal)
- [UO.SetGlobalShared](API-UO-SetGlobalShared)
- [UO.GetGlobalShared](API-UO-GetGlobalShared)
