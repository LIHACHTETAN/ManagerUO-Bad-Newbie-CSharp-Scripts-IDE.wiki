# Как запускаются AutoLoad и обычные скрипты C#

Manager и Full Client запускают скрипты C# в сеансе соответствующего персонажа. Эти внутренние методы отвечают за выбор AutoLoad, подготовку файла и выполнение команды. Принятый запрос поступает в обработку, а результат приходит после её завершения.

| Внутренний метод | Назначение | Входные данные | Результат | Вызовы |
| --- | --- | --- | --- | --- |
| `CaptureAutoloadControls` | Собирает текущее состояние панели AutoLoad. | Профиль персонажа и текущая операция AutoLoad. | Список файлов, выбранный путь, состояние, сообщение и номер операции. | `GetAutoloadFileNames`, `SelectKnownAutoloadFileName` |
| `TrySetSelectedAutoloadFile` | Выбирает существующий файл AutoLoad и сохраняет изменение профиля. | Имя файла и разрешение выбрать файл по умолчанию. | Истину для принятого выбора, в том числе при повторном выборе того же файла. | `OnSelectedAutoloadSelectionChanged`, `ProfileManager.SaveCurrentProfile` |
| `RequestSelectedAutoloadAction` | Запрашивает загрузку, перезагрузку или выгрузку. | Действие, признак автозапуска и необязательная функция завершения. | Принят ли запрос. Функция завершения получает результат и сообщение. | `RequestIdeFileRemoval`, `ReadSelectedAutoloadForAction` |
| `ReadSavedLaunchSourceAsync` | Читает сохранённый код или использует текст проверенной версии файла. | Полный путь и токен отмены. | Текст и метку версии файла, если файловая система её поддерживает. | `FileContentHash.CaptureStamp` |
| `GetLaunchProcedures` | Находит процедуры, проверяет зависимости и готовит запуск. | Код, пути, параметры сеанса и необязательное имя процедуры. | Найденные процедуры и, если возможно, снимок для повторного использования. | `CSharpLaunchCatalogue.DependenciesAreCurrent`, `CSharpScriptEngine.PrepareSubmissionLaunchAsync`, `DiscoverProcedures` |
| `ReloadFileCore` | Обновляет процедуры обычного скрипта после чтения или правки. | Путь, необязательный текст редактора и номер запроса. | Обновлённые процедуры или ошибку чтения файла. | `ReadSavedLaunchSourceAsync`, `GetLaunchProcedures`, `QueueLaunchPreparation` |
| `RunChatCommandCore` | Разбирает команду чата. Вызов `UO.Method(...)` пропускает поиск в выбранном AutoLoad. | Текст команды и необязательный запрос запуска. | Была ли команда принята или обработана. | `ParseChatCommand`, `ExecuteInlineScriptCommand`, `QueueSelectedAutoloadCommand` |
| `BeginSelectedAutoloadPreparation` | Привязывает подготовку к текущему выбору AutoLoad. | Номер операции, токен сеанса и необязательный родительский токен. | Источник отмены подготовки, связанный с переданными токенами. | `CancellationTokenSource.CreateLinkedTokenSource` |

Сохранённый файл читается заново, если изменились его идентификатор или время изменения. Зависимости проверяются отдельно. При смене AutoLoad отменяется устаревшая подготовка, а запущенный скрипт сохраняет свою версию кода. Явная выгрузка или перезагрузка AutoLoad останавливает процедуры выбранного файла.

[Правила запуска AutoLoad](RU-AutoLoad-and-Macros#autoload-launch-rules) · [Как выполняются команды движка](RU-Runtime-Call-Flow)
