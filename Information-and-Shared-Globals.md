[Українська](Information-and-Shared-Globals) · [Русский](RU-Information-and-Shared-Globals) · [English](EN-Information-and-Shared-Globals) · [Deutsch](DE-Information-and-Shared-Globals) · [Français](FR-Information-and-Shared-Globals) · [Italiano](IT-Information-and-Shared-Globals) · [Español](ES-Information-and-Shared-Globals) · [繁體中文](ZH-TW-Information-and-Shared-Globals) · [日本語](JA-Information-and-Shared-Globals) · [한국어](KO-Information-and-Shared-Globals)

# Info / Hide / Mount / Global

Команди Info повертають дані скрипту. За наявності ігрового вікна вони додатково відкривають таблицю: назва поля ліворуч, значення праворуч, роздільники, виділення, Ctrl+C та прокрутка. Без графічного клієнта таблиця не створюється. Показуються всі дані, доступні клієнту; закриті дані сервера отримати неможливо.

Info описує предмет або персонажа; InfoTile — землю чи статику; InfoGump — вибране серверне вікно; InfoGumps — усі активні серверні вікна. Без аргументів Info та InfoTile пропонують target у графічному клієнті. У режимі без вікна передайте явний serial або координати; повернений рядок безаргументної форми є повідомленням про target, а не результатом вибору.

Hide приховує завантажений об’єкт лише в цьому клієнті. Команда не застосовує навичку Hiding. Власного персонажа приховувати не можна. У формі без параметрів використовується target; з serial — пряме приховування; type та координати вибирають відповідний об’єкт.

Mount і Dismount надсилають протокольний запит використання об’єкта без ручного подвійного кліку та без політики атаки у war mode. Результат int — поточний serial предмета шару Mount, а не прапорець успіху. Відповідь сервера асинхронна: після Mount результат ще може бути 0, а Dismount може повернути serial до підтвердження зняття. Перевіряйте ObjAtLayer("Mount") після відповіді сервера.

SetGlobal і GetGlobal мають спільний простір для всіх скриптів і профілів, також між процесами Full Client та Client. Значення зберігаються як рядки; відсутній ключ повертає "N/A". Регістр ключа враховується. Форми з region використовують пару region/name. Файл Manager/Game Manager/CSharp/globals.json читається свіжим під міжпроцесним блокуванням; перезапуск не стирає значення. Shared-форми є явними синонімами того самого сховища.

Префікс налаштовується в C# Scripts IDE. Нижче # — лише приклад префікса. Параметри відокремлюються пробілами; лапки зберігають текст як один параметр. id означає serial, type означає graphic. xy x y [z] вибирає перший завантажений об’єкт у точці; type без координат — перший знайдений відповідний об’єкт. Для InfoTile третій аргумент форми (x,y,map) — номер карти, а не Z.

InfoGump() та чат InfoGump last / Info Gump Last Gump читають останнє активне серверне вікно. Явний ID вибирає конкретне вікно. Саме інформаційне вікно не замінює останній серверний gump. InfoGumps повертає список і його таблицю, якщо графічне вікно відкрите.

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
