[Українська](Script-Gameplay-Settings) · [English](EN-Script-Gameplay-Settings) · [Русский](RU-Script-Gameplay-Settings) · [Deutsch](DE-Script-Gameplay-Settings) · [Français](FR-Script-Gameplay-Settings) · [Italiano](IT-Script-Gameplay-Settings) · [Español](ES-Script-Gameplay-Settings) · [繁體中文](ZH-TW-Script-Gameplay-Settings) · [日本語](JA-Script-Gameplay-Settings) · [한국어](KO-Script-Gameplay-Settings)

# Состояние выполнения и игровые настройки

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Правило начальных значений относится к обычному новому запуску; вложенный UO.Exec("exec Name") копирует текущие настройки вызвавшего скрипта, а явно переданный контекст запуска сохраняет свой снимок.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Это общая настройка host текущего персонажа/сессии. Она является явным исключением из локальных настроек выполнения; setter скрипта и команда чата изменяют одну проверенную конфигурацию host.

Политика принадлежит игровой сессии и конкретным серверным окнам, а не графическому Profile. Она сохраняется после завершения скрипта и отсоединения UI; снимается соответствующей командой, закрытием окна или очисткой мира.

Галочка C# IDE в GUI управляет редактором, а не выполнением движка. Явное разрешение модуля сессии в Manager — отдельное управление.

## Начальное значение

Для новых конфигураций: видимость GUI и скрипта — 18; графический периметр — 14; IgnoreStamina=true в отдельных конфигурациях; IgnoreDistance=false; пауза после отключения=false. Явные сохранённые значения не перезаписываются. Явные параметры команды, включая moveThroughNPC, имеют собственный смысл и не подменяются настройкой GUI.

## Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

## Параметры

В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

| UO | Назначение | Начальное значение |
| --- | --- | --- |
| [UO.AutoloadFile](RU-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) | выбор стартового файла | `"autoload.csx"` |
| [UO.AutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) | задержка автоматической покупки | `3` |
| [UO.AutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) | автоматическая покупка | `false` |
| [UO.AutoBuyLists](RU-UO-Topic-gameplay-settings-Part-2#uoautobuylists) | списки правил покупки | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) | правила покупки | `[]` |
| [UO.AutoCloseDoorDelayMs](RU-UO-Topic-gameplay-settings#uoautoclosedoordelayms) | задержка закрытия двери | `0` |
| [UO.AutoCloseDoors](RU-UO-Topic-gameplay-settings#uoautoclosedoors) | закрытие дверей позади игрока | `false` |
| [UO.AutoLootBagSerial](RU-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) | сумка для добычи | `0` |
| [UO.AutoLootDelay](RU-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) | задержка сбора добычи | `600` |
| [UO.AutoLootEnabled](RU-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) | автоматический сбор добычи | `false` |
| [UO.AutoLootFromGround](RU-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) | сбор с земли | `false` |
| [UO.AutoLootLists](RU-UO-Topic-gameplay-settings-Part-2#uoautolootlists) | списки правил добычи | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoLootRange](RU-UO-Topic-gameplay-settings-Part-2#uoautolootrange) | радиус сбора добычи | `2` |
| [UO.AutoLootRules](RU-UO-Topic-gameplay-settings-Part-2#uoautolootrules) | правила добычи | `[]` |
| [UO.AutoNavigateAroundObstacles](RU-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) | обход препятствий в командах Step | `false` |
| [UO.AutoSellDelay](RU-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) | задержка автоматической продажи | `3` |
| [UO.AutoSellEnabled](RU-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) | автоматическая продажа | `false` |
| [UO.AutoSellLists](RU-UO-Topic-gameplay-settings-Part-2#uoautoselllists) | списки правил продажи | `[{"Id":"default","Name":"Default","Enabled":true}]` |
| [UO.AutoSellRules](RU-UO-Topic-gameplay-settings-Part-2#uoautosellrules) | правила продажи | `[]` |
| [UO.ObstacleLookAhead](RU-UO-Topic-gameplay-settings#uoobstaclelookahead) | проверка маршрута вперёд | `3` |
| [UO.ObstacleScanDistance](RU-UO-Topic-gameplay-settings#uoobstaclescandistance) | боковой бюджет обхода | `2` |
| [UO.ViewRange](RU-UO-Topic-gameplay-settings#uoviewrange) | запрошенная дальность видимости | `18` |
| [UO.IgnoreDistanceCheck](RU-UO-Topic-gameplay-settings#uoignoredistancecheck) | пропуск локальной проверки расстояния | `false` |
| [UO.IgnoreStaminaCheck](RU-UO-Topic-gameplay-settings#uoignorestaminacheck) | пропуск локального порога выносливости | `true` |
| [UO.KeepGumpOpen](RU-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) | удержание игрового окна открытым | `null` |
| [UO.YokoAutoloadFile](RU-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) | выбор стартового файла | `"autoload.csx"` |
| [UO.YokoCommandPrefix](RU-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) | префикс команд чата | `","` |
| [UO.YokoPauseScriptsOnDisconnect](RU-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) | пауза после потери соединения | `false` |
| [UO.YokoSingleProcedureExecution](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) | допуск одной процедуры | `false` |
| [UO.YokoSingleProcedurePerFile](RU-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) | последовательные процедуры одного файла | `false` |

## Реальное поведение

Клиент отправляет запрос дальности `0xC8`: максимум дальности GUI, активных скриптов и явно заданной дальности чата. Завершение владельца освобождает запрос. Ответ сервера ограничивает сохранение объектов, не переписывая значения GUI/скрипта. `FindDistance` задаётся отдельно.

Для данного выполнения true задаёт `moveCheckStamina=0`, false — 1. Проход через персонажей задаётся отдельным порогом `moveThroughNPC`; его явное значение не подменяется GUI IgnoreStamina. Сервер может отклонить движение.

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Контроллер запоминает пройденную дверь и настройки владельца. Закрывается только наблюдаемая открытая дверь из доступной позиции; Stop отменяет отложенные действия. Задержка не меняет серверные правила.

[Manager: окна, журналы и карта](RU-Manager-Workspace-and-Journals)
