# Runtime API — Basic

[Basic: конструкции и примеры](Basic-Language-Manual) · [Все имена](Runtime-API-Alphabetical-Index)

Встроенные функции Basic вызываются без UO. Игровой API требует UO. [Правило имён и миграция](API-Basic-ApiNames).

<a id="api-abs"></a>
### [Abs](API-Abs)

Возвращает модуль числа.

<a id="api-arraycontains"></a>
### [ArrayContains](API-ArrayContains)

Проверяет наличие элемента во внешнем уровне массива.

<a id="api-asc"></a>
### [ASC](API-ASC)

Читает код первого символа либо разбирает целое число; смысл зависит от количества аргументов.

<a id="api-atn"></a>
### [Atn](API-Atn)

Вычисляет арктангенс.

<a id="api-basicmod"></a>
### [BasicMod](API-BasicMod)

Вычисляет остаток целочисленного деления. В BASIC также используется оператор Mod.

<a id="api-basicxor"></a>
### [BasicXor](API-BasicXor)

Логическое исключающее ИЛИ двух числовых условий. Это не побитовый XOR масок.

<a id="api-cbool"></a>
### [CBool](API-CBool)

Преобразует число в числовой признак истинности.

<a id="api-cdbl"></a>
### [CDbl](API-CDbl)

Преобразует числовое значение или текст в Decimal.

<a id="api-chr"></a>
### [Chr](API-Chr)

Создаёт строку по Unicode-коду.

<a id="api-cint"></a>
### [CInt](API-CInt)

Округляет до ближайшего целого, ровно половину — от нуля.

<a id="api-clng"></a>
### [CLng](API-CLng)

Округляет до ближайшего целого, ровно половину — от нуля.

<a id="api-contains"></a>
### [contains](API-contains)

Проверяет наличие всех битов маски, подстроки либо элемента массива в зависимости от видов аргументов.

<a id="api-cos"></a>
### [Cos](API-Cos)

Вычисляет косинус.

<a id="api-csng"></a>
### [CSng](API-CSng)

Преобразует числовое значение или текст в Decimal.

<a id="api-cstr"></a>
### [CStr](API-CStr)

Преобразует значение скрипта в текст.

<a id="api-dictionary"></a>
### [Dictionary](API-Dictionary)

Dictionary() создаёт словарь ключ → значение. Методы вызываются у полученного объекта. Числовые и текстовые ключи различаются; "ore" и "Ore" — разные ключи.

<a id="api-exp"></a>
### [Exp](API-Exp)

Возводит e в степень.

<a id="api-file"></a>
### [File](API-File)

Создаёт объект для построчного чтения целых чисел и записи локального файла. Сам вызов File ещё не открывает файл.

<a id="api-fix"></a>
### [Fix](API-Fix)

Отбрасывает дробную часть к нулю.

<a id="api-getarraylength"></a>
### [GetArrayLength](API-GetArrayLength)

Читает длину внешнего уровня массива.

<a id="api-getword"></a>
### [GetWord](API-GetWord)

Выделяет слово по индексу после разделения строки.

<a id="api-getwordcount"></a>
### [GetWordCount](API-GetWordCount)

Считает непустые слова после разделения строки.

<a id="api-hex"></a>
### [Hex](API-Hex)

Форматирует целое в шестнадцатеричный текст.

<a id="api-instr"></a>
### [InStr](API-InStr)

Ищет первое вхождение подстроки с заданной позиции.

<a id="api-instrrev"></a>
### [InStrRev](API-InStrRev)

Ищет последнее вхождение подстроки.

<a id="api-int"></a>
### [Int](API-Int)

Int(value) округляет число Basic вниз, к минус бесконечности.

<a id="api-isnumeric"></a>
### [IsNumeric](API-IsNumeric)

Проверяет возможность числового разбора.

<a id="api-lcase"></a>
### [LCase](API-LCase)

Переводит буквы в нижний регистр.

<a id="api-left"></a>
### [left](API-left)

Возвращает часть строки с начала.

<a id="api-len"></a>
### [len](API-len)

Возвращает длину строки или текстового представления числа.

<a id="api-list"></a>
### [List](API-List)

List() создаёт упорядоченный список изменяемой длины. Сохраните полученный объект в переменную: items.Add — метод объекта, отдельной глобальной команды List.Add нет.

<a id="api-log"></a>
### [Log](API-Log)

Вычисляет натуральный логарифм.

<a id="api-ltrim"></a>
### [LTrim](API-LTrim)

Удаляет крайние пробельные символы слева.

<a id="api-memorystream"></a>
### [MemoryStream](API-MemoryStream)

Создаёт пустой двоичный поток в памяти для совместимых команд, например HTTP_Get(URL,stream).

<a id="api-message"></a>
### [message](API-message)



<a id="api-messagebox"></a>
### [messagebox](API-messagebox)



<a id="api-mid"></a>
### [mid](API-mid)

Выделяет часть строки; у двух форм разное начало отсчёта.

<a id="api-now"></a>
### [Now](API-Now)

Читает прошедшее время runtime в миллисекундах.

<a id="api-remain"></a>
### [remain](API-remain)

Проверяет наличие одного действия, сохранённого регистратором SetRec для UseRec.

<a id="api-replace"></a>
### [Replace](API-Replace)

Заменяет все точные вхождения подстроки.

<a id="api-rgb"></a>
### [RGB](API-RGB)

Упаковывает три компонента цвета в совместимое целое TColor.

<a id="api-right"></a>
### [right](API-right)

Возвращает часть строки с конца.

<a id="api-rnd"></a>
### [Rnd](API-Rnd)

Возвращает псевдослучайную дробь с управлением последовательностью.

<a id="api-round"></a>
### [Round](API-Round)

Округляет до заданного количества знаков после точки, половину — к ближайшему чётному.

<a id="api-rtrim"></a>
### [RTrim](API-RTrim)

Удаляет крайние пробельные символы справа.

<a id="api-sgn"></a>
### [Sgn](API-Sgn)

Возвращает знак числа.

<a id="api-sin"></a>
### [Sin](API-Sin)

Вычисляет синус.

<a id="api-sleep"></a>
### [sleep](API-sleep)



<a id="api-space"></a>
### [Space](API-Space)

Создаёт строку из обычных пробелов.

<a id="api-sqr"></a>
### [Sqr](API-Sqr)

Вычисляет квадратный корень.

<a id="api-str"></a>
### [str](API-Str)

Str(value) преобразует скалярное значение Basic в текст.

<a id="api-strcomp"></a>
### [StrComp](API-StrComp)

Сравнивает две строки по ordinal-порядку UTF-16.

<a id="api-string"></a>
### [String](API-String)

Повторяет один символ заданное число раз.

<a id="api-tan"></a>
### [Tan](API-Tan)

Вычисляет тангенс.

<a id="api-timer"></a>
### [Timer](API-Timer)

Читает прошедшее время от начала runtime в секундах.

<a id="api-trim"></a>
### [Trim](API-Trim)

Удаляет крайние пробельные символы с обеих сторон.

<a id="api-ucase"></a>
### [UCase](API-UCase)

Переводит буквы в верхний регистр.

<a id="api-val"></a>
### [val](API-val)

Разбирает всю строку как целое либо дробное число.

<a id="api-wait"></a>
### [wait](API-wait)
