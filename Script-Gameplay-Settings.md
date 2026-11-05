[Українська](Script-Gameplay-Settings) · [English](EN-Script-Gameplay-Settings) · [Русский](RU-Script-Gameplay-Settings) · [Deutsch](DE-Script-Gameplay-Settings) · [Français](FR-Script-Gameplay-Settings) · [Italiano](IT-Script-Gameplay-Settings) · [Español](ES-Script-Gameplay-Settings) · [繁體中文](ZH-TW-Script-Gameplay-Settings) · [日本語](JA-Script-Gameplay-Settings) · [한국어](KO-Script-Gameplay-Settings)

# Стан виконання та ігрові налаштування

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Це правило початкових значень стосується звичайного нового запуску; вкладений UO.Exec("exec Name") копіює поточні налаштування скрипта, який його викликав, а явно переданий контекст запуску зберігає свій знімок.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Це спільне налаштування host для поточного персонажа/сесії. Воно є явним винятком із локальних налаштувань виконання; setter скрипта та команда чату змінюють ту саму перевірену конфігурацію host.

Політика належить ігровій сесії та конкретним серверним вікнам, а не графічному Profile. Вона зберігається після завершення скрипта і від’єднання UI; вимикається відповідною командою, закриттям вікна або очищенням світу.

Галочка C# IDE у GUI керує редактором, а не виконанням рушія. Явний дозвіл модуля сесії в Manager є окремим керуванням.

## Початкове значення

Нові конфігурації: дальність видимості GUI та скрипта — 18; графічний периметр — 14; IgnoreStamina — true в окремих конфігураціях; IgnoreDistance — false; пауза після відключення — false. Явні збережені значення не перезаписуються. Параметри конкретної команди, зокрема moveThroughNPC, мають власний зміст і не підміняються GUI-налаштуванням.

## Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

## Параметри

C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

| UO | Призначення | Початкове значення |
| --- | --- | --- |
| [UO.AutoloadFile](UO-Topic-gameplay-settings-Part-3#uoautoloadfile) | вибір стартового файлу | `"autoload.csx"` |
| [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uoautobuydelay) | затримка автоматичної купівлі | `3` |
| [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) | автоматична купівля | `false` |
| [UO.AutoBuyLists](UO-Topic-gameplay-settings-Part-2#uoautobuylists) | списки правил купівлі | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uoautobuyrules) | правила купівлі | `[]` |
| [UO.AutoCloseDoorDelayMs](UO-Topic-gameplay-settings#uoautoclosedoordelayms) | затримка закриття дверей | `0` |
| [UO.AutoCloseDoors](UO-Topic-gameplay-settings#uoautoclosedoors) | закриття дверей позаду | `false` |
| [UO.AutoLootBagSerial](UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) | сумка для здобичі | `0` |
| [UO.AutoLootDelay](UO-Topic-gameplay-settings-Part-2#uoautolootdelay) | затримка збирання здобичі | `600` |
| [UO.AutoLootEnabled](UO-Topic-gameplay-settings-Part-2#uoautolootenabled) | автоматичне збирання здобичі | `false` |
| [UO.AutoLootFromGround](UO-Topic-gameplay-settings-Part-2#uoautolootfromground) | збирання з землі | `false` |
| [UO.AutoLootLists](UO-Topic-gameplay-settings-Part-2#uoautolootlists) | списки правил здобичі | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoLootRange](UO-Topic-gameplay-settings-Part-2#uoautolootrange) | радіус збирання здобичі | `2` |
| [UO.AutoLootRules](UO-Topic-gameplay-settings-Part-2#uoautolootrules) | правила здобичі | `[]` |
| [UO.AutoNavigateAroundObstacles](UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) | обхід перешкод у командах Step | `false` |
| [UO.AutoSellDelay](UO-Topic-gameplay-settings-Part-2#uoautoselldelay) | затримка автоматичного продажу | `3` |
| [UO.AutoSellEnabled](UO-Topic-gameplay-settings-Part-2#uoautosellenabled) | автоматичний продаж | `false` |
| [UO.AutoSellLists](UO-Topic-gameplay-settings-Part-2#uoautoselllists) | списки правил продажу | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoSellRules](UO-Topic-gameplay-settings-Part-2#uoautosellrules) | правила продажу | `[]` |
| [UO.ObstacleLookAhead](UO-Topic-gameplay-settings#uoobstaclelookahead) | перевірка маршруту наперед | `3` |
| [UO.ObstacleScanDistance](UO-Topic-gameplay-settings#uoobstaclescandistance) | бічний бюджет обходу | `2` |
| [UO.ViewRange](UO-Topic-gameplay-settings#uoviewrange) | запитана дальність видимості | `18` |
| [UO.IgnoreDistanceCheck](UO-Topic-gameplay-settings#uoignoredistancecheck) | пропуск локальної перевірки відстані | `false` |
| [UO.IgnoreStaminaCheck](UO-Topic-gameplay-settings#uoignorestaminacheck) | пропуск локального порога витривалості | `true` |
| [UO.KeepGumpOpen](UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) | утримання ігрового вікна відкритим | `null` |
| [UO.YokoAutoloadFile](UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) | вибір стартового файлу | `"autoload.csx"` |
| [UO.YokoCommandPrefix](UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) | префікс команд чату | `","` |
| [UO.YokoPauseScriptsOnDisconnect](UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) | пауза після втрати з’єднання | `false` |
| [UO.YokoSingleProcedureExecution](UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) | допуск однієї процедури | `false` |
| [UO.YokoSingleProcedurePerFile](UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) | послідовні процедури одного файлу | `false` |

## Реальна поведінка

Надсилається запит дальності `0xC8`: максимум GUI-дальності, активних скриптів та явно заданої дальності чату. Завершення власника звільняє його запит. Відповідь сервера обмежує збереження об’єктів, не переписуючи запити GUI/скрипта. `FindDistance` — окрема настройка.

У поточному виконанні true встановлює `moveCheckStamina=0`, false — 1. Перевірки персонажів задаються окремим `moveThroughNPC`; явний поріг цієї команди не замінюється IgnoreStamina GUI. Сервер може відхилити рух.

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Контролер запам’ятовує двері, крізь які пройшов персонаж, та налаштування власника. Закриття виконується лише для спостережуваних відкритих дверей у досяжній позиції; Stop скасовує відкладені дії. Затримка не змінює серверні правила.

[Manager: вікна, журнали та карта](Manager-Workspace-and-Journals)
