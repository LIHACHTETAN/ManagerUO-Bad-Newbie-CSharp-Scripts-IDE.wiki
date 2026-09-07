# Runtime API — Постоянное состояние

**Версия 51.0.1 · Символов: 278**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-abs"></a>
### [Abs](API-Abs)

Absolute value; preserves integer/floating value as supported by the runtime.

<a id="api-asc"></a>
### [ASC](API-ASC)

ASC(text) возвращает код первого UTF-16 символа или 0 для пустой строки. ASC(text,defaultValue) выполняет другую операцию: преобразует текст в Integer, а при ошибке возвращает defaultValue. Двухаргументная форма понимает шестнадцатеричные строки через NumberConversions.

<a id="api-atn"></a>
### [Atn](API-Atn)

Arctangent in radians.

<a id="api-cbool"></a>
### [CBool](API-CBool)

Converts a value to a Boolean.

<a id="api-cdbl"></a>
### [CDbl](API-CDbl)

Converts to a floating-point number.

<a id="api-chr"></a>
### [Chr](API-Chr)

Returns a character for the supplied numeric code.

<a id="api-cint"></a>
### [CInt](API-CInt)

Преобразует к 32-битному Integer с округлением половин от нуля. CLng в этом runtime тоже 32-битный, а не Int64. Для предсказуемого результата используйте числа в диапазоне Integer.

<a id="api-clng"></a>
### [CLng](API-CLng)

Преобразует к 32-битному Integer с округлением половин от нуля. CLng в этом runtime тоже 32-битный, а не Int64. Для предсказуемого результата используйте числа в диапазоне Integer.

<a id="api-contains"></a>
### [contains](API-contains)

Для двух чисел проверяет наличие всех битов маски: (collection AND flag)=flag. Для двух строк проверяет точную регистрозависимую подстроку. Для массива проверяет наличие равного элемента. Возвращает 1 или 0.

<a id="api-cos"></a>
### [Cos](API-Cos)

Cosine of an angle in radians.

<a id="api-csng"></a>
### [CSng](API-CSng)

Converts to a floating-point number.

<a id="api-cstr"></a>
### [CStr](API-CStr)

Converts a value to text.

<a id="api-exp"></a>
### [Exp](API-Exp)

Exponential function e raised to the supplied power.

<a id="api-fix"></a>
### [Fix](API-Fix)

Truncates the fractional part toward zero.

<a id="api-flying"></a>
### [Flying](API-Flying)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-frozen"></a>
### [Frozen](API-Frozen)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getaltname"></a>
### [GetAltName](API-GetAltName)

Возвращает «альтернативное имя» объекта с ObjID .

<a id="api-getautobuydelay"></a>
### [GetAutoBuyDelay](API-GetAutoBuyDelay)

Возвращает задержку (в миллисекундах), применяемую после каждой операции авто-покупки через AutoBuy или AutoBuyEx .

<a id="api-getautoselldelay"></a>
### [GetAutoSellDelay](API-GetAutoSellDelay)

Возвращает задержку (в миллисекундах), применяемую после каждой операции авто-продажи через AutoSell .

<a id="api-getbuffbarinfo"></a>
### [GetBuffBarInfo](API-GetBuffBarInfo)

Возвращает список активных баффов и дебаффов персонажа.

<a id="api-getcliloc"></a>
### [GetCliloc](API-GetCliloc)

Возвращает текст тултипа объекта с ObjID в виде готовой строки.

<a id="api-getclilocbyid"></a>
### [GetClilocByID](API-GetClilocByID)

Возвращает локализованную cliloc-строку по указанному ClilocID .

<a id="api-getcolor"></a>
### [GetColor](API-GetColor)

Возвращает цвет (hue) объекта с ObjID .

<a id="api-getcontent"></a>
### [GetContent](API-GetContent)

Возвращает содержимое контейнера с ID в виде массива записей TContentItemData .

<a id="api-getdex"></a>
### [GetDex](API-GetDex)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-getdir"></a>
### [GetDir](API-GetDir)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - направление, от 0 до 7

<a id="api-geteasyuo"></a>
### [GetEasyUO](API-GetEasyUO)

Возвращает значение глобальной переменной EasyUO по её индексу num .

<a id="api-getflags"></a>
### [GetFlags](API-GetFlags)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-getflying"></a>
### [GetFlying](API-GetFlying)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getfrozen"></a>
### [GetFrozen](API-GetFrozen)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getgraphic"></a>
### [GetGraphic](API-GetGraphic)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - тип обьекта

<a id="api-getinfo"></a>
### [GetInfo](API-GetInfo)

В текущей реализации принимает точную строку "character" и возвращает имя своего персонажа. Для любого другого значения возвращает строку "UNKNOWN". Это не команда окна Info и не универсальный запрос произвольного свойства.

<a id="api-getint"></a>
### [GetInt](API-GetInt)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-getlocked"></a>
### [GetLocked](API-GetLocked)

Читает флаг паралича загруженного персонажа: 1 — IsParalyzed установлен, иначе 0. Не проверяет замок сундука или двери.

<a id="api-getmapcell"></a>
### [GetMapCell](API-GetMapCell)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-getmobile"></a>
### [GetMobile](API-GetMobile)

Возвращает детальные данные о мобайле с ID в виде записи TMobileData .

<a id="api-getmobiles"></a>
### [GetMobiles](API-GetMobiles)

Enumerates loaded World.Mobiles only; ordinary Item objects are excluded. Optional filters and nearest ordering are applied by the shared Search Core.

<a id="api-getname"></a>
### [GetName](API-GetName)

Возвращает имя объекта с ObjID .

<a id="api-getparalisa"></a>
### [GetParalisa](API-GetParalisa)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getparalysed"></a>
### [GetParalysed](API-GetParalysed)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getparalyzed"></a>
### [GetParalyzed](API-GetParalyzed)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-getparent"></a>
### [GetParent](API-GetParent)

Возвращает ID родительского контейнера объекта с ObjID .

<a id="api-getprice"></a>
### [GetPrice](API-GetPrice)

Возвращает цену объекта с ObjID .

<a id="api-getquantity"></a>
### [GetQuantity](API-GetQuantity)

Возвращает размер стека (количество) объекта с ObjID .

<a id="api-getquestarrow"></a>
### [GetQuestArrow](API-GetQuestArrow)

Returns the quest-arrow state directly as [exists, x, y]. This is the Yoko adaptation of the historical Pascal var/out point.

<a id="api-getresist"></a>
### [GetResist](API-GetResist)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-getrun"></a>
### [GetRun](API-GetRun)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - бежит ли он.

<a id="api-getstatlockstate"></a>
### [GetStatLockState](API-GetStatLockState)

Возвращает состояние блокировки указанной характеристики.

<a id="api-getstr"></a>
### [GetStr](API-GetStr)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-getsurfacez"></a>
### [GetSurfaceZ](API-GetSurfaceZ)

Возвращает среднюю высоту поверхности (Z) ландшафтных тайлов в указанной точке карты.

<a id="api-gettitle"></a>
### [GetTitle](API-GetTitle)

Возвращает титул (суффикс) объекта или мобила с указанным ObjID .

<a id="api-gettooltip"></a>
### [GetTooltip](API-GetTooltip)

Reads the current Object Property List. If the OPL is not cached yet, Yoko requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-gettooltiprec"></a>
### [GetTooltipRec](API-GetTooltipRec)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-getusercodepage"></a>
### [GetUserCodepage](API-GetUserCodepage)

Возвращает CodePage кодировки Encoding.Default текущего .NET runtime. Это не переключатель языка клиента и не обещание Windows ANSI-кодировки; современный .NET обычно возвращает UTF-8 (65001).

<a id="api-getword"></a>
### [GetWord](API-GetWord)

Разбивает строку на слова и возвращает слово с индексом ОТ НУЛЯ. Без delimiter используются пробельные символы, пустые части удаляются. Недоступный индекс возвращает пустую строку.

<a id="api-hex"></a>
### [Hex](API-Hex)

Formats an integer as hexadecimal text.

<a id="api-instr"></a>
### [InStr](API-InStr)

Finds a substring. BASIC positions are one-based; zero means not found.

<a id="api-instrrev"></a>
### [InStrRev](API-InStrRev)

Finds the last occurrence of a substring. BASIC positions are one-based; zero means not found.

<a id="api-int"></a>
### [Int](API-Int)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-isflying"></a>
### [IsFlying](API-IsFlying)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-isfrozen"></a>
### [IsFrozen](API-IsFrozen)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-isnumeric"></a>
### [IsNumeric](API-IsNumeric)

Returns true when the supplied value can be parsed as a number.

<a id="api-isparalysed"></a>
### [IsParalysed](API-IsParalysed)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-isparalyzed"></a>
### [IsParalyzed](API-IsParalyzed)

мобайл is paralyzed (frozen), False otherwise.

<a id="api-lcase"></a>
### [LCase](API-LCase)

Converts text to lower case.

<a id="api-left"></a>
### [left](API-left)

Returns characters from the start of a string.

<a id="api-len"></a>
### [len](API-len)

Returns the length of the supplied string.

<a id="api-log"></a>
### [Log](API-Log)

Natural logarithm; use a positive input.

<a id="api-ltrim"></a>
### [LTrim](API-LTrim)

Removes leading whitespace.

<a id="api-mid"></a>
### [mid](API-mid)

Историческая форма mid(text,start,length) использует индекс с НУЛЯ. Форма mid(text,start) использует позицию с ЕДИНИЦЫ и возвращает остаток строки; start<=1 означает начало. Эти две перегрузки нельзя считать одинаковыми по системе индексов.

<a id="api-now"></a>
### [Now](API-Now)

Возвращает миллисекунды с запуска runtime как Integer, ограничивая результат диапазоном 0…2147483647. Это не текущая дата и не Unix timestamp.

<a id="api-paralysed"></a>
### [Paralysed](API-Paralysed)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-paralyzed"></a>
### [Paralyzed](API-Paralyzed)

Возвращает True , если собственный персонаж в данный момент парализован (заморожен), иначе False .

<a id="api-remain"></a>
### [remain](API-remain)

Возвращает 1, если сохранённое через UO.SetRec действие доступно для UO.UseRec, иначе 0. Аргументов нет. Это не длина строки, не остаток массива и не оставшееся время.

<a id="api-replace"></a>
### [Replace](API-Replace)

Заменяет все точные вхождения search в строке. Пустая search возвращает исходный текст без изменений.

<a id="api-rgb"></a>
### [RGB](API-RGB)

Combines red, green and blue components into an integer RGB value.

<a id="api-right"></a>
### [right](API-right)

Returns characters from the end of a string.

<a id="api-rnd"></a>
### [Rnd](API-Rnd)

Возвращает Decimal в диапазоне [0,1). Вызов без аргументов или с положительным аргументом даёт следующее значение. Rnd(0) повторяет последнее; если его ещё нет, создаётся первое. Отрицательный аргумент детерминированно задаёт seed для этого runtime. Последовательность не обещает побитового совпадения с VBA.

<a id="api-round"></a>
### [Round](API-Round)

Округляет Decimal по правилу midpoint-to-even. digits ограничивается диапазоном 0–15; без второго аргумента равно 0. Поэтому Round(2.5) даёт 2.

<a id="api-rtrim"></a>
### [RTrim](API-RTrim)

Removes trailing whitespace.

<a id="api-sgn"></a>
### [Sgn](API-Sgn)

Returns -1, 0 or 1 for negative, zero or positive input.

<a id="api-sin"></a>
### [Sin](API-Sin)

Sine of an angle in radians.

<a id="api-sleep"></a>
### [sleep](API-sleep)

Pauses this script for the specified milliseconds. Cancellation stops the wait; the game thread keeps running.

<a id="api-space"></a>
### [Space](API-Space)

Returns the requested number of spaces.

<a id="api-sqr"></a>
### [Sqr](API-Sqr)

Square root; use a nonnegative input.

<a id="api-str"></a>
### [Str](API-Str)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-strcomp"></a>
### [StrComp](API-StrComp)

Compares strings, returning a negative value, zero or a positive value.

<a id="api-string"></a>
### [String](API-String)

Repeats the supplied character the requested number of times.

<a id="api-tan"></a>
### [Tan](API-Tan)

Tangent of an angle in radians.

<a id="api-trim"></a>
### [Trim](API-Trim)

Removes leading and trailing whitespace.

<a id="api-ucase"></a>
### [UCase](API-UCase)

Converts text to upper case.

<a id="api-uo-adddir"></a>
### [UO.AddDir](API-UO-AddDir)

Добавляет переданные значения в одноимённый список совместимости текущего runtime. Элементы сериализуются через |; это изменение локального списка, а не самостоятельное игровое действие.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](API-UO-AddFigure)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](API-UO-AddGate)

Команда служит для добавления заряда гейта в стандартный рунбук Object.

<a id="api-uo-alarm"></a>
### [UO.Alarm](API-UO-Alarm)

Печатает в клиентский журнал строку "Alarm" либо переданный текст, если такая форма зарегистрирована. Эта реализация не включает красное мигание иконки внешнего Stealth.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](API-UO-AlwaysRun)

Изменяет состояние галочки в опциях клиента Always Run (если клиент поддерживает эту опцию).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](API-UO-ApiNameExists)

Возвращает 1, если указанное имя вызываемой команды зарегистрировано в runtime, иначе 0. Для проверки числа аргументов используйте ApiSignatureExists, для значений без вызова — ApiParameterExists.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](API-UO-ApiParameterExists)

Проверяет зарегистрированное runtime-значение или именованный объект. Возвращает 1 или 0. Пустое имя даёт 0; проверяются варианты с UO. и без префикса.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](API-UO-ApiSignatureExists)

Возвращает 1, если существует регистрация указанного имени с заданным числом аргументов. Это проверка имени и арности, а не подтверждение типов значений или доступности игрового объекта.

<a id="api-uo-arm"></a>
### [UO.Arm](API-UO-Arm)

Снимает всё оружие, потом вооружается набором my_name, запомненым предварительно командой SetArm.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](API-UO-AutoBuy)

Устанавливает автоматический хук для покупки у вендоров.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](API-UO-AutoBuyEx)

Расширенная версия AutoBuy с дополнительной фильтрацией по цене и имени предмета.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](API-UO-AutoSell)

Устанавливает автоматический хук для продажи вендорам.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](API-UO-BandageSelf)

Пытается использовать бинты на текущем персонаже.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](API-UO-BookSetHeader)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](API-UO-Bow)

Выполняет жест «поклон» — персонаж кланяется.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](API-UO-BoxHack)

Устаревшая команда исправления другого нативного клиента. В ClassicUO только печатает сообщение, что такой патч не требуется. Не меняет движение, речь или контейнеры.

<a id="api-uo-buy"></a>
### [UO.Buy](API-UO-Buy)

К имени вендора name дописывает ключевое слово покупки из файла injection.ini (обычно это buy) и произносит эту фразу, после чего покупает в меню покупки, которое покажет вендор, вещи согласно списку list.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](API-UO-CanChangeName)

Возвращает указатель на возможность изменения имени указанного персонажа.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](API-UO-CheckLag)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](API-UO-CheckLOS)

Положительный результат требует достижения конечной точки. Превышение лимита обхода и недопустимые координаты не считаются успехом.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](API-UO-CircleTrans)

Изменяет состояние галочки в опциях клиента Transparency Circle.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](API-UO-ClearFigures)

Clears every client-side map figure created through the Yoko `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](API-UO-ClearInfoWindow)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](API-UO-CloseUO)

Закрыть окно клиента Ultima Online.

<a id="api-uo-concolor"></a>
### [UO.ConColor](API-UO-ConColor)

Меняет цвет текста, который пишет Injection в консоли.

<a id="api-uo-connect"></a>
### [UO.Connect](API-UO-Connect)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](API-UO-ConsoleEntryReply)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](API-UO-ConsoleEntryUnicodeReply)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](API-UO-ConvertIntegerToFlags)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](API-UO-Disarm)

Снимает предметы из обеих рук (правой и левой) в рюкзак персонажа.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](API-UO-Disconnect)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](API-UO-Dismount)

Слезть с коня, причём в бекпак положить "седло" - обьект связаный с лошадью, см.

<a id="api-uo-dist"></a>
### [UO.Dist](API-UO-Dist)

Возвращает расстояние в тайлах между двумя точками ( X1 , Y1 ) и ( X2 , Y2 ).

<a id="api-uo-drag"></a>
### [UO.Drag](API-UO-Drag)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](API-UO-Dump)

Записывает все вещи известные в мире в лог-файл, с указанием основных параметров.

<a id="api-uo-dye"></a>
### [UO.Dye](API-UO-Dye)

Старая команда поддерживаемая для совместимости.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](API-UO-EmoteAction)

Передаёт строковое имя анимации/действия в GameActions.EmoteAction. Это действие персонажа, а не печать обычного текста в журнал.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](API-UO-EUO2ID)

Декодирует буквенную запись EasyUO в числовой идентификатор. Обе команды используют DecodeEasyUoId; результат — Integer, а не hex-строка.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](API-UO-EUO2Inj)

Преобразует буквенную запись serial EasyUO (основание 26, A=0) в hex-строку Injection. Буквы нечувствительны к регистру; небуквенные символы пропускаются. Обратная функция — Inj2EUO.

<a id="api-uo-exists"></a>
### [UO.Exists](API-UO-Exists)

Проверяет, присутствует ли serial в загруженном мире клиента: 1 — объект найден, 0 — нет. Строковая перегрузка сначала разрешает имя объекта. Отсутствие в клиентском мире не доказывает удаление на сервере.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](API-UO-ExtendedInfo)

Возвращает расширенную информацию о персонаже в виде записи TExtendedInfo .

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](API-UO-FillInfoWindow)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](API-UO-FillNewWindow)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](API-UO-FilterSpeech)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](API-UO-FilterWeather)

Включает/выключает разрешение на изменение погоды.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](API-UO-FixTalk)

Устаревшая команда исправления другого нативного клиента. В ClassicUO только печатает сообщение, что такой патч не требуется. Не меняет движение, речь или контейнеры.

<a id="api-uo-flying"></a>
### [UO.Flying](API-UO-Flying)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](API-UO-FontColor)

Устанавливает цвет речи вашего персонажа.

<a id="api-uo-forget"></a>
### [UO.Forget](API-UO-Forget)

Удаляет обьект из памяти Injection.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](API-UO-FoundedParamId)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](API-UO-Frozen)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](API-UO-FunRunning)

Возвращает 1, если процедура найдена менеджером Yoko и сейчас выполняется, иначе 0. Аргумент — имя процедуры.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](API-UO-GameServerIPString)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gate"></a>
### [UO.Gate](API-UO-Gate)

Команда служит для установки гейта по руне runenumber в стандартном рунбуке.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](API-UO-GetAltName)

Возвращает «альтернативное имя» объекта с ObjID .

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](API-UO-GetAutoBuyDelay)

Возвращает задержку (в миллисекундах), применяемую после каждой операции авто-покупки через AutoBuy или AutoBuyEx .

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](API-UO-GetAutoSellDelay)

Возвращает задержку (в миллисекундах), применяемую после каждой операции авто-продажи через AutoSell .

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](API-UO-GetBuffBarInfo)

Возвращает список активных баффов и дебаффов персонажа.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](API-UO-GetCliloc)

Возвращает текст тултипа объекта с ObjID в виде готовой строки.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](API-UO-GetClilocByID)

Возвращает локализованную cliloc-строку по указанному ClilocID .

<a id="api-uo-getcolor"></a>
### [UO.GetColor](API-UO-GetColor)

Возвращает цвет (hue) объекта с ObjID .

<a id="api-uo-getcontent"></a>
### [UO.GetContent](API-UO-GetContent)

Возвращает содержимое контейнера с ID в виде массива записей TContentItemData .

<a id="api-uo-getdex"></a>
### [UO.GetDex](API-UO-GetDex)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](API-UO-GetDir)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - направление, от 0 до 7

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](API-UO-GetEasyUO)

Возвращает значение глобальной переменной EasyUO по её индексу num .

<a id="api-uo-getflags"></a>
### [UO.GetFlags](API-UO-GetFlags)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](API-UO-GetFlying)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](API-UO-GetFrozen)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](API-UO-GetGraphic)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - тип обьекта

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](API-UO-GetInfo)

В текущей реализации принимает точную строку "character" и возвращает имя своего персонажа. Для любого другого значения возвращает строку "UNKNOWN". Это не команда окна Info и не универсальный запрос произвольного свойства.

<a id="api-uo-getint"></a>
### [UO.GetInt](API-UO-GetInt)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](API-UO-GetLocked)

Читает флаг паралича загруженного персонажа: 1 — IsParalyzed установлен, иначе 0. Не проверяет замок сундука или двери.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](API-UO-GetMapCell)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](API-UO-GetMobile)

Возвращает детальные данные о мобайле с ID в виде записи TMobileData .

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](API-UO-GetMobiles)

Enumerates loaded World.Mobiles only; ordinary Item objects are excluded. Optional filters and nearest ordering are applied by the shared Search Core.

<a id="api-uo-getname"></a>
### [UO.GetName](API-UO-GetName)

Возвращает имя объекта с ObjID .

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](API-UO-GetParalisa)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](API-UO-GetParalysed)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](API-UO-GetParalyzed)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-getparent"></a>
### [UO.GetParent](API-UO-GetParent)

Возвращает ID родительского контейнера объекта с ObjID .

<a id="api-uo-getprice"></a>
### [UO.GetPrice](API-UO-GetPrice)

Возвращает цену объекта с ObjID .

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](API-UO-GetQuantity)

Возвращает размер стека (количество) объекта с ObjID .

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](API-UO-GetQuestArrow)

Returns the quest-arrow state directly as [exists, x, y]. This is the Yoko adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](API-UO-GetResist)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](API-UO-GetRun)

Возвращает параметр обьекта (по умолчанию - персонажа игрока) - бежит ли он.

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](API-UO-GetStatLockState)

Возвращает состояние блокировки указанной характеристики.

<a id="api-uo-getstr"></a>
### [UO.GetStr](API-UO-GetStr)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](API-UO-GetSurfaceZ)

Возвращает среднюю высоту поверхности (Z) ландшафтных тайлов в указанной точке карты.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](API-UO-GetTitle)

Возвращает титул (суффикс) объекта или мобила с указанным ObjID .

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](API-UO-GetTooltip)

Reads the current Object Property List. If the OPL is not cached yet, Yoko requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](API-UO-GetTooltipRec)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](API-UO-GetUserCodepage)

Возвращает CodePage кодировки Encoding.Default текущего .NET runtime. Это не переключатель языка клиента и не обещание Windows ANSI-кодировки; современный .NET обычно возвращает UTF-8 (65001).

<a id="api-uo-getword"></a>
### [UO.GetWord](API-UO-GetWord)

Разбивает строку на слова и возвращает слово с индексом ОТ НУЛЯ. Без delimiter используются пробельные символы, пустые части удаляются. Недоступный индекс возвращает пустую строку.

<a id="api-uo-ground"></a>
### [UO.Ground](API-UO-Ground)

Возвращает специальное значение, обозначающее землю как цель или место назначения в методах работы с предметами и поиска.

<a id="api-uo-help"></a>
### [UO.Help](API-UO-Help)

Печатает подсказку об использовании UO.* и пути к Manual в настройках Yoko. Это краткая подсказка, а не загрузка справки из интернета.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](API-UO-HelpRequest)

Отправляет серверу запрос на показ окна помощи (аналогично нажатию кнопки «Help» в игровом клиенте).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](API-UO-Hex2Int)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](API-UO-HTTP_Body)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](API-UO-HTTP_Get)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported Yoko MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](API-UO-HTTP_Header)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](API-UO-HTTP_Post)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-info"></a>
### [UO.Info](API-UO-Info)

Без аргумента включает локальный прицел для выбора загруженного предмета или персонажа. После выбора открывает окно Yoko Object Information и выводит информацию в журнал. Форма Info(serial) сразу выводит текст об указанном объекте в журнал и не открывает инспектор. Если интерактивный выбор недоступен, форма без аргумента использует lasttarget. Для земли и статических тайлов служит InfoTile.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](API-UO-InfoColor)

Выводит цвет объекта в журнал в шестнадцатеричном виде 0xHHHH. Без аргумента используется lasttarget; возвращаемого значения нет.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](API-UO-Inj2EUO)

Преобразует 32-битный serial в буквенную запись с основанием 26 (A=0). Serial=0 даёт "A". Обратная функция — EUO2Inj.

<a id="api-uo-inparty"></a>
### [UO.InParty](API-UO-InParty)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](API-UO-Int)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](API-UO-Int2Hex)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](API-UO-InviteToParty)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](API-UO-IsFemale)

мобайл has the female flag set, False otherwise.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](API-UO-IsFlying)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](API-UO-IsFrozen)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](API-UO-IsHouse)

Возвращает True , если указанный объект является мульти-объектом (дом, корабль или другая многотайловая структура), иначе False .

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](API-UO-IsMovable)

Возвращает True , если указанный объект является перемещаемым, иначе False .

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](API-UO-IsParalysed)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](API-UO-IsParalyzed)

мобайл is paralyzed (frozen), False otherwise.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](API-UO-IsRunning)

мобайл is currently running, False otherwise.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](API-UO-IsYellowHits)

Возвращает True , если у указанного мобайла жёлтая полоса здоровья (указывает на неуязвимость или особый статус), иначе False .

<a id="api-uo-keypress"></a>
### [UO.KeyPress](API-UO-KeyPress)

Эмулирует нажатие клавиши по Windows virtual-key коду. Необязательные count и delay задают число повторений и задержку после каждого нажатия: по умолчанию 1 и 105 мс. Press является алиасом KeyPress. Ввод получает активное окно ОС; команда сама не активирует клиент.

<a id="api-uo-launch"></a>
### [UO.Launch](API-UO-Launch)

Запускает внешнюю программу filename с параметрами parameter

<a id="api-uo-light"></a>
### [UO.Light](API-UO-Light)

Изменяет освещение в игре.

<a id="api-uo-lineid"></a>
### [UO.LineID](API-UO-LineID)

Возвращает серийный номер (ID) говорящего из последней найденной записи журнала.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](API-UO-LineIndex)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](API-UO-LineName)

Возвращает имя говорящего из последней найденной записи журнала.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](API-UO-LOSOptions)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The Yoko implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](API-UO-MFGI)

Выводит текущий список найденных serial через | в формате 0xXXXXXXXX. Не запускает новый поиск.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](API-UO-MobileCanBeRenamed)

Возвращает True , если указанный мобайл может быть переименован (например, пет или фолловер), иначе False .

<a id="api-uo-morph"></a>
### [UO.Morph](API-UO-Morph)

Меняет тело вашего персонажа на указаный тип.

<a id="api-uo-msg"></a>
### [UO.Msg](API-UO-Msg)

Выводит текст на сервер.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](API-UO-OpenDoor)

Отправляет серверу запрос на открытие двери перед персонажем.

<a id="api-uo-paralysed"></a>
### [UO.Paralysed](API-UO-Paralysed)

Читает зарегистрированное значение текущего состояния персонажа/клиента или runtime. Тип указан в сигнатуре; для записи используйте соответствующий Set-метод, если он зарегистрирован.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](API-UO-Paralyzed)

Возвращает True , если собственный персонаж в данный момент парализован (заморожен), иначе False .

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](API-UO-PartyAcceptInvite)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](API-UO-PartyCanLootMe)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](API-UO-PartyDeclineInvite)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](API-UO-PartyLeave)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](API-UO-Picking)

Возвращает 1, если курсор клиента удерживает поднятый предмет, иначе 0. Это состояние операции переноса, не состояние target.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](API-UO-PlayWav)

Воспроизводит WAV-файл асинхронно.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](API-UO-PredictedX)

Возвращает предсказанную координату X персонажа на основе текущей траектории движения.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](API-UO-PredictedY)

Возвращает предсказанную координату Y персонажа на основе текущей траектории движения.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](API-UO-PredictedZ)

Возвращает предсказанную координату Z (высоту) персонажа на основе текущей траектории движения.

<a id="api-uo-press"></a>
### [UO.Press](API-UO-Press)

Эмулирует нажатие клавиши по Windows virtual-key коду. Необязательные count и delay задают число повторений и задержку после каждого нажатия: по умолчанию 1 и 105 мс. Press является алиасом KeyPress. Ввод получает активное окно ОС; команда сама не активирует клиент.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](API-UO-ProxyIP)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](API-UO-ProxyPort)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](API-UO-QuestRequest)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](API-UO-Random)

Возвращает случайное целое число в диапазоне 0..maxnumber

<a id="api-uo-rename"></a>
### [UO.Rename](API-UO-Rename)

Посылает запрос переименования персонажа mobile в newName. Сервер решает, разрешено ли переименование. Команда ничего не возвращает.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](API-UO-RenameMobile)

Отправляет серверу запрос на переименование указанного мобайла.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](API-UO-RequestStats)

Отправляет серверу пакет запроса статуса для указанного мобайла.

<a id="api-uo-resend"></a>
### [UO.Resend](API-UO-Resend)

Обновляет как минимум точные координаты персонажа, а на многих шардах так же окружающие предметы.

<a id="api-uo-salute"></a>
### [UO.Salute](API-UO-Salute)

Выполняет анимацию салюта (эмоцию) персонажем.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](API-UO-ScanInt)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](API-UO-Set)

В этой реализации изменяет только три именованные настройки: finddistance (расстояние поиска), grabdelay (задержка переноса в мс), equipfordress (режим экипировки при Dress). Имена сравниваются без учёта регистра. Числовая и строковая перегрузки используют один путь; строка поддерживает 0x/0X, неверное число превращается в 0. Неизвестное имя не меняет настройки и не вызывает ошибку. Это не универсальный setter всех 310 runtime-значений.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](API-UO-SetARExtParams)

The values are no longer stored as inert runtime-only strings. Yoko passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](API-UO-SetArm)

Запоминает одетое на персонаже вооружение под именем набора Name.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](API-UO-SetAutoBuyDelay)

Устанавливает задержку (в миллисекундах) между автоматическими покупками, запускаемыми AutoBuy / AutoBuyEx .

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](API-UO-SetAutoSellDelay)

Устанавливает задержку (в миллисекундах) между автоматическими продажами, запускаемыми AutoSell .

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](API-UO-SetBadLocation)

Помечает тайл карты как непроходимый для системы поиска пути.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](API-UO-SetCatchBag)

Назначает контейнер в качестве «catch bag» — все предметы, получаемые персонажем (добыча, обмен и т.д.), автоматически перемещаются в этот контейнер.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](API-UO-SetDefault)

Команда служит для установки руны по умолчанию в стандартном рунбуке.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](API-UO-SetEasyUO)

Записывает значение в общий реестр EasyUO (только Windows).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](API-UO-SetEvent)

Registers or removes a legacy Yoko event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=FALSE/0` is one-shot and is automatically disabled after the first matching transition; `repeat=TRUE/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](API-UO-SetEventProc)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](API-UO-SetRec)

`UO.SetRec()` is the v50 one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](API-UO-SetSeason)

Устанавливает сезон согласно season_num: 0 - по умолчанию (текущий) 1 - spring (весна) 2 - summer (лето) 3 - fall (осень) 4 - winter (зима) 5 - desolation (засуха)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](API-UO-SetShowZ)

Сохраняет локальный флаг showZ (0/1). В 51.0.1 этот флаг не подключён к отрисовке: команда сама не включает отображение высоты. Не следует описывать её как действующий переключатель UI.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](API-UO-SetSilentMode)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`False`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`True`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](API-UO-SetStatLockState)

Отправляет серверу запрос на изменение состояния блокировки характеристики персонажа.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](API-UO-SetStatState)

Алиас для SetStatLockState .

<a id="api-uo-shardname"></a>
### [UO.ShardName](API-UO-ShardName)

Возвращает имя шарда, к которому персонаж сейчас подключён (или был подключён последним).

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](API-UO-ShutdownWindows)

Зарегистрированное совместимое имя, выполнение которого в ClassicUO явно запрещено: выбрасывает NativeSubrutineException. Windows не выключается. Не используйте как рабочую команду завершения системы.

<a id="api-uo-snap"></a>
### [UO.Snap](API-UO-Snap)

Сохраняет снимок клиента через TakeScreenshot. Без аргументов выбираются стандартное имя, quality=100 и includeUi=1. quality ограничивается 1–100; includeUi определяет включение интерфейса. Возвращает результат клиентской операции сохранения.

<a id="api-uo-snoop"></a>
### [UO.Snoop](API-UO-Snoop)

Открывает пустой контейнер, аналогичный Object, или показаному прицелом если параметры не указаны.

<a id="api-uo-sound"></a>
### [UO.Sound](API-UO-Sound)

Проигрывает игровой звук согласно номеру sndnumber.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](API-UO-StealthCnt)

Возвращает количество шагов, которые сделал персонаж в скрытном (Stealth) режиме.

<a id="api-uo-stealthinfo"></a>
### [UO.StealthInfo](API-UO-StealthInfo)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / Yoko Injection runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current Yoko IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-str"></a>
### [UO.Str](API-UO-Str)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](API-UO-TicksAnim)

Возвращает сохранённую метку Timer в десятых долях секунды. В этой реализации она обновляется, в частности, при успешной проверке Move(). Это не отдельный счётчик кадров анимации.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](API-UO-TicksUse)

Возвращает сохранённую метку UO.Timer для применения объекта. Единица — десятая доля секунды.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](API-UO-ToggleFly)

Переключает режим полёта для персонажа-Гаргульи.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](API-UO-UnsetArm)

Убирает из памяти запомненый набор вооружения Name.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](API-UO-UnsetCatchBag)

Сбрасывает текущий «catch bag».

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](API-UO-UseFromGround)

Ищет объект указанного типа и цвета на земле, затем использует (double-click) его.

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](API-UO-UseOtherPaperdollScroll)

Открывает скролл статуса персонажа (Character Status, из окна папердолла) для указанного мобайла.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](API-UO-UseProxy)

Compatibility query for proxy mode. The current ClassicUO/Yoko embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](API-UO-UseRec)

Replays the command and typed arguments stored by the v50 `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](API-UO-UseSelfPaperdollScroll)

Открывает скролл статуса персонажа (Character Status, из окна папердолла) для текущего персонажа.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](API-UO-UseVirtue)

Активирует указанную добродетель.

<a id="api-uo-version"></a>
### [UO.Version](API-UO-Version)

Prints the real Yoko product version from the active ClassicUO / BadNewbie / Yoko Injection client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.

<a id="api-val"></a>
### [val](API-val)

Преобразует десятичный Integer или дробное число из текста; неверный формат даёт 0. Для hex используйте UO.Hex2Int или двухаргументный ASC.
