# Runtime API — Постоянное состояние

**Категория Runtime:** Постійний стан · **Элементов:** 280

Содержимое этой страницы сгенерировано из фактической регистрации InjectionScript Runtime. Пользовательские `SUB` и `FUNCTION` сюда не включаются.

[← Сообщения клиента](Runtime-API-23-Client-Messages) · [Оглавление API](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Поиск маршрута →](Runtime-API-25-Pathfinding)

## Команды раздела

- [`Abs`](#api-abs) — `Function`
- [`ASC`](#api-asc) — `Function`
- [`Atn`](#api-atn) — `Function`
- [`CBool`](#api-cbool) — `Function`
- [`CDbl`](#api-cdbl) — `Function`
- [`Chr`](#api-chr) — `Function`
- [`CInt`](#api-cint) — `Function`
- [`CLng`](#api-clng) — `Function`
- [`contains`](#api-contains) — `Function`
- [`Cos`](#api-cos) — `Function`
- [`CSng`](#api-csng) — `Function`
- [`CStr`](#api-cstr) — `Function`
- [`Exp`](#api-exp) — `Function`
- [`Fix`](#api-fix) — `Function`
- [`Flying`](#api-flying) — `Function`
- [`Frozen`](#api-frozen) — `Function`
- [`GetAltName`](#api-getaltname) — `Function`
- [`GetAutoBuyDelay`](#api-getautobuydelay) — `Function`
- [`GetAutoSellDelay`](#api-getautoselldelay) — `Function`
- [`GetBuffBarInfo`](#api-getbuffbarinfo) — `Function`
- [`GetCliloc`](#api-getcliloc) — `Function`
- [`GetClilocByID`](#api-getclilocbyid) — `Function`
- [`GetColor`](#api-getcolor) — `Function`
- [`GetContent`](#api-getcontent) — `Function`
- [`GetDex`](#api-getdex) — `Function`
- [`GetDir`](#api-getdir) — `Function`
- [`GetEasyUO`](#api-geteasyuo) — `Function`
- [`GetFlags`](#api-getflags) — `Function`
- [`GetFlying`](#api-getflying) — `Function`
- [`GetFrozen`](#api-getfrozen) — `Function`
- [`GetGraphic`](#api-getgraphic) — `Function`
- [`GetInfo`](#api-getinfo) — `Function`
- [`GetInt`](#api-getint) — `Function`
- [`GetLocked`](#api-getlocked) — `Function`
- [`GetMapCell`](#api-getmapcell) — `Function`
- [`GetMobile`](#api-getmobile) — `Function`
- [`GetMobiles`](#api-getmobiles) — `Function`
- [`GetName`](#api-getname) — `Function`
- [`GetParalisa`](#api-getparalisa) — `Function`
- [`GetParalysed`](#api-getparalysed) — `Function`
- [`GetParalyzed`](#api-getparalyzed) — `Function`
- [`GetParent`](#api-getparent) — `Function`
- [`GetPrice`](#api-getprice) — `Function`
- [`GetQuantity`](#api-getquantity) — `Function`
- [`GetQuestArrow`](#api-getquestarrow) — `Function`
- [`GetResist`](#api-getresist) — `Function`
- [`GetRun`](#api-getrun) — `Function`
- [`GetStatLockState`](#api-getstatlockstate) — `Function`
- [`GetStr`](#api-getstr) — `Function`
- [`GetSurfaceZ`](#api-getsurfacez) — `Function`
- [`GetTitle`](#api-gettitle) — `Function`
- [`GetTooltip`](#api-gettooltip) — `Function`
- [`GetTooltipRec`](#api-gettooltiprec) — `Function`
- [`GetUserCodepage`](#api-getusercodepage) — `Function`
- [`GetWord`](#api-getword) — `Function`
- [`Hex`](#api-hex) — `Function`
- [`InStr`](#api-instr) — `Function`
- [`InStrRev`](#api-instrrev) — `Function`
- [`Int`](#api-int) — `Function`
- [`IsFlying`](#api-isflying) — `Function`
- [`IsFrozen`](#api-isfrozen) — `Function`
- [`IsNumeric`](#api-isnumeric) — `Function`
- [`IsParalysed`](#api-isparalysed) — `Function`
- [`IsParalyzed`](#api-isparalyzed) — `Function`
- [`LCase`](#api-lcase) — `Function`
- [`left`](#api-left) — `Function`
- [`len`](#api-len) — `Function`
- [`Log`](#api-log) — `Function`
- [`LTrim`](#api-ltrim) — `Function`
- [`mid`](#api-mid) — `Function`
- [`Now`](#api-now) — `Function`
- [`Paralysed`](#api-paralysed) — `Function`
- [`Paralyzed`](#api-paralyzed) — `Function`
- [`remain`](#api-remain) — `Function`
- [`Replace`](#api-replace) — `Function`
- [`RGB`](#api-rgb) — `Function`
- [`right`](#api-right) — `Function`
- [`Rnd`](#api-rnd) — `Function`
- [`Round`](#api-round) — `Function`
- [`RTrim`](#api-rtrim) — `Function`
- [`Sgn`](#api-sgn) — `Function`
- [`Sin`](#api-sin) — `Function`
- [`sleep`](#api-sleep) — `Command`
- [`Space`](#api-space) — `Function`
- [`Sqr`](#api-sqr) — `Function`
- [`str`](#api-str) — `Function`
- [`StrComp`](#api-strcomp) — `Function`
- [`String`](#api-string) — `Function`
- [`Tan`](#api-tan) — `Function`
- [`Trim`](#api-trim) — `Function`
- [`UCase`](#api-ucase) — `Function`
- [`UO.AddDir`](#api-uo-adddir) — `Command`
- [`UO.AddFigure`](#api-uo-addfigure) — `Function`
- [`UO.AddGate`](#api-uo-addgate) — `Command`
- [`UO.Alarm`](#api-uo-alarm) — `Function`
- [`UO.AlwaysRun`](#api-uo-alwaysrun) — `Command`
- [`UO.ApiNameExists`](#api-uo-apinameexists) — `Function`
- [`UO.ApiParameterExists`](#api-uo-apiparameterexists) — `Function`
- [`UO.ApiSignatureExists`](#api-uo-apisignatureexists) — `Function`
- [`UO.Arm`](#api-uo-arm) — `Command`
- [`UO.AutoBuy`](#api-uo-autobuy) — `Function`
- [`UO.AutoBuyEx`](#api-uo-autobuyex) — `Function`
- [`UO.AutoSell`](#api-uo-autosell) — `Function`
- [`UO.BandageSelf`](#api-uo-bandageself) — `Command`
- [`UO.BookSetHeader`](#api-uo-booksetheader) — `Function`
- [`UO.Bow`](#api-uo-bow) — `Function`
- [`UO.BoxHack`](#api-uo-boxhack) — `Command`
- [`UO.Buy`](#api-uo-buy) — `Command`
- [`UO.CanChangeName`](#api-uo-canchangename) — `Function`
- [`UO.CheckLag`](#api-uo-checklag) — `Function`
- [`UO.CheckLOS`](#api-uo-checklos) — `Function`
- [`UO.CircleTrans`](#api-uo-circletrans) — `Command`
- [`UO.ClearFigures`](#api-uo-clearfigures) — `Function`
- [`UO.ClearInfoWindow`](#api-uo-clearinfowindow) — `Function`
- [`UO.CloseUO`](#api-uo-closeuo) — `Command`
- [`UO.ConColor`](#api-uo-concolor) — `Command`
- [`UO.Connect`](#api-uo-connect) — `Function`
- [`UO.ConsoleEntryReply`](#api-uo-consoleentryreply) — `Function`
- [`UO.ConsoleEntryUnicodeReply`](#api-uo-consoleentryunicodereply) — `Function`
- [`UO.ConvertIntegerToFlags`](#api-uo-convertintegertoflags) — `Function`
- [`UO.Disarm`](#api-uo-disarm) — `Function`
- [`UO.Disconnect`](#api-uo-disconnect) — `Function`
- [`UO.Dismount`](#api-uo-dismount) — `Command`
- [`UO.Dist`](#api-uo-dist) — `Function`
- [`UO.Drag`](#api-uo-drag) — `Command`
- [`UO.Dump`](#api-uo-dump) — `Command`
- [`UO.Dye`](#api-uo-dye) — `Command`
- [`UO.EmoteAction`](#api-uo-emoteaction) — `Command`
- [`UO.EUO2ID`](#api-uo-euo2id) — `Function`
- [`UO.EUO2Inj`](#api-uo-euo2inj) — `Function`
- [`UO.Exists`](#api-uo-exists) — `Function`
- [`UO.ExtendedInfo`](#api-uo-extendedinfo) — `Function`
- [`UO.FillInfoWindow`](#api-uo-fillinfowindow) — `Function`
- [`UO.FillNewWindow`](#api-uo-fillnewwindow) — `Function`
- [`UO.FilterSpeech`](#api-uo-filterspeech) — `Command`
- [`UO.FilterWeather`](#api-uo-filterweather) — `Command`
- [`UO.FixTalk`](#api-uo-fixtalk) — `Command`
- [`UO.Flying`](#api-uo-flying) — `Function`
- [`UO.FontColor`](#api-uo-fontcolor) — `Command`
- [`UO.Forget`](#api-uo-forget) — `Command`
- [`UO.FoundedParamId`](#api-uo-foundedparamid) — `Function`
- [`UO.Frozen`](#api-uo-frozen) — `Function`
- [`UO.FunRunning`](#api-uo-funrunning) — `Function`
- [`UO.GameServerIPString`](#api-uo-gameserveripstring) — `Function`
- [`UO.Gate`](#api-uo-gate) — `Command`
- [`UO.GetAltName`](#api-uo-getaltname) — `Function`
- [`UO.GetAutoBuyDelay`](#api-uo-getautobuydelay) — `Function`
- [`UO.GetAutoSellDelay`](#api-uo-getautoselldelay) — `Function`
- [`UO.GetBuffBarInfo`](#api-uo-getbuffbarinfo) — `Function`
- [`UO.GetCliloc`](#api-uo-getcliloc) — `Function`
- [`UO.GetClilocByID`](#api-uo-getclilocbyid) — `Function`
- [`UO.GetColor`](#api-uo-getcolor) — `Function`
- [`UO.GetContent`](#api-uo-getcontent) — `Function`
- [`UO.GetDex`](#api-uo-getdex) — `Function`
- [`UO.GetDir`](#api-uo-getdir) — `Function`
- [`UO.GetEasyUO`](#api-uo-geteasyuo) — `Function`
- [`UO.GetFlags`](#api-uo-getflags) — `Function`
- [`UO.GetFlying`](#api-uo-getflying) — `Function`
- [`UO.GetFrozen`](#api-uo-getfrozen) — `Function`
- [`UO.GetGraphic`](#api-uo-getgraphic) — `Function`
- [`UO.GetInfo`](#api-uo-getinfo) — `Function`
- [`UO.GetInt`](#api-uo-getint) — `Function`
- [`UO.GetLocked`](#api-uo-getlocked) — `Function`
- [`UO.GetMapCell`](#api-uo-getmapcell) — `Function`
- [`UO.GetMobile`](#api-uo-getmobile) — `Function`
- [`UO.GetMobiles`](#api-uo-getmobiles) — `Function`
- [`UO.GetName`](#api-uo-getname) — `Function`
- [`UO.GetParalisa`](#api-uo-getparalisa) — `Function`
- [`UO.GetParalysed`](#api-uo-getparalysed) — `Function`
- [`UO.GetParalyzed`](#api-uo-getparalyzed) — `Function`
- [`UO.GetParent`](#api-uo-getparent) — `Function`
- [`UO.GetPrice`](#api-uo-getprice) — `Function`
- [`UO.GetQuantity`](#api-uo-getquantity) — `Function`
- [`UO.GetQuestArrow`](#api-uo-getquestarrow) — `Function`
- [`UO.GetResist`](#api-uo-getresist) — `Function`
- [`UO.GetRun`](#api-uo-getrun) — `Function`
- [`UO.GetStatLockState`](#api-uo-getstatlockstate) — `Function`
- [`UO.GetStr`](#api-uo-getstr) — `Function`
- [`UO.GetSurfaceZ`](#api-uo-getsurfacez) — `Function`
- [`UO.GetTitle`](#api-uo-gettitle) — `Function`
- [`UO.GetTooltip`](#api-uo-gettooltip) — `Function`
- [`UO.GetTooltipRec`](#api-uo-gettooltiprec) — `Function`
- [`UO.GetUserCodepage`](#api-uo-getusercodepage) — `Function`
- [`UO.GetWord`](#api-uo-getword) — `Function`
- [`UO.Ground`](#api-uo-ground) — `Function`
- [`UO.Help`](#api-uo-help) — `Command`
- [`UO.HelpRequest`](#api-uo-helprequest) — `Function`
- [`UO.Hex2Int`](#api-uo-hex2int) — `Function`
- [`UO.HTTP_Body`](#api-uo-http-body) — `Function`
- [`UO.HTTP_Get`](#api-uo-http-get) — `Function`
- [`UO.HTTP_Header`](#api-uo-http-header) — `Function`
- [`UO.HTTP_Post`](#api-uo-http-post) — `Function`
- [`UO.Info`](#api-uo-info) — `Command`
- [`UO.InfoColor`](#api-uo-infocolor) — `Command`
- [`UO.Inj2EUO`](#api-uo-inj2euo) — `Function`
- [`UO.InParty`](#api-uo-inparty) — `Function`
- [`UO.Int`](#api-uo-int) — `Function`
- [`UO.Int2Hex`](#api-uo-int2hex) — `Function`
- [`UO.InviteToParty`](#api-uo-invitetoparty) — `Function`
- [`UO.IsFemale`](#api-uo-isfemale) — `Function`
- [`UO.IsFlying`](#api-uo-isflying) — `Function`
- [`UO.IsFrozen`](#api-uo-isfrozen) — `Function`
- [`UO.IsHouse`](#api-uo-ishouse) — `Function`
- [`UO.IsMovable`](#api-uo-ismovable) — `Function`
- [`UO.IsParalysed`](#api-uo-isparalysed) — `Function`
- [`UO.IsParalyzed`](#api-uo-isparalyzed) — `Function`
- [`UO.IsRunning`](#api-uo-isrunning) — `Function`
- [`UO.IsYellowHits`](#api-uo-isyellowhits) — `Function`
- [`UO.KeyPress`](#api-uo-keypress) — `Command`
- [`UO.Launch`](#api-uo-launch) — `Command`
- [`UO.Light`](#api-uo-light) — `Command`
- [`UO.LineID`](#api-uo-lineid) — `Function`
- [`UO.LineIndex`](#api-uo-lineindex) — `Function`
- [`UO.LineName`](#api-uo-linename) — `Function`
- [`UO.LOSOptions`](#api-uo-losoptions) — `Function`
- [`UO.MFGI`](#api-uo-mfgi) — `Command`
- [`UO.MobileCanBeRenamed`](#api-uo-mobilecanberenamed) — `Function`
- [`UO.Morph`](#api-uo-morph) — `Command`
- [`UO.Msg`](#api-uo-msg) — `Command`
- [`UO.OpenDoor`](#api-uo-opendoor) — `Command`
- [`UO.Paralysed`](#api-uo-paralysed) — `Function`
- [`UO.Paralyzed`](#api-uo-paralyzed) — `Function`
- [`UO.PartyAcceptInvite`](#api-uo-partyacceptinvite) — `Function`
- [`UO.PartyCanLootMe`](#api-uo-partycanlootme) — `Function`
- [`UO.PartyDeclineInvite`](#api-uo-partydeclineinvite) — `Function`
- [`UO.PartyLeave`](#api-uo-partyleave) — `Function`
- [`UO.Picking`](#api-uo-picking) — `Function`
- [`UO.PlayWav`](#api-uo-playwav) — `Function`
- [`UO.PredictedX`](#api-uo-predictedx) — `Function`
- [`UO.PredictedY`](#api-uo-predictedy) — `Function`
- [`UO.PredictedZ`](#api-uo-predictedz) — `Function`
- [`UO.Press`](#api-uo-press) — `Command`
- [`UO.ProxyIP`](#api-uo-proxyip) — `Function`
- [`UO.ProxyPort`](#api-uo-proxyport) — `Function`
- [`UO.QuestRequest`](#api-uo-questrequest) — `Function`
- [`UO.Random`](#api-uo-random) — `Function`
- [`UO.Rename`](#api-uo-rename) — `Command`
- [`UO.RenameMobile`](#api-uo-renamemobile) — `Function`
- [`UO.RequestStats`](#api-uo-requeststats) — `Function`
- [`UO.Resend`](#api-uo-resend) — `Command`
- [`UO.Salute`](#api-uo-salute) — `Function`
- [`UO.ScanInt`](#api-uo-scanint) — `Function`
- [`UO.Set`](#api-uo-set) — `Command`
- [`UO.SetARExtParams`](#api-uo-setarextparams) — `Function`
- [`UO.SetArm`](#api-uo-setarm) — `Command`
- [`UO.SetAutoBuyDelay`](#api-uo-setautobuydelay) — `Function`
- [`UO.SetAutoSellDelay`](#api-uo-setautoselldelay) — `Function`
- [`UO.SetBadLocation`](#api-uo-setbadlocation) — `Function`
- [`UO.SetCatchBag`](#api-uo-setcatchbag) — `Command`
- [`UO.SetDefault`](#api-uo-setdefault) — `Command`
- [`UO.SetEasyUO`](#api-uo-seteasyuo) — `Command`
- [`UO.SetEvent`](#api-uo-setevent) — `Command`
- [`UO.SetEventProc`](#api-uo-seteventproc) — `Function`
- [`UO.SetRec`](#api-uo-setrec) — `Command`
- [`UO.SetSeason`](#api-uo-setseason) — `Command`
- [`UO.SetShowZ`](#api-uo-setshowz) — `Command`
- [`UO.SetSilentMode`](#api-uo-setsilentmode) — `Function`
- [`UO.SetStatLockState`](#api-uo-setstatlockstate) — `Function`
- [`UO.SetStatState`](#api-uo-setstatstate) — `Function`
- [`UO.ShardName`](#api-uo-shardname) — `Function`
- [`UO.ShutdownWindows`](#api-uo-shutdownwindows) — `Command`
- [`UO.Snap`](#api-uo-snap) — `Command`
- [`UO.Snoop`](#api-uo-snoop) — `Command`
- [`UO.Sound`](#api-uo-sound) — `Command`
- [`UO.StealthCnt`](#api-uo-stealthcnt) — `Function`
- [`UO.StealthInfo`](#api-uo-stealthinfo) — `Function`
- [`UO.Str`](#api-uo-str) — `Function`
- [`UO.TicksAnim`](#api-uo-ticksanim) — `Function`
- [`UO.TicksUse`](#api-uo-ticksuse) — `Function`
- [`UO.ToggleFly`](#api-uo-togglefly) — `Function`
- [`UO.UnsetArm`](#api-uo-unsetarm) — `Command`
- [`UO.UnsetCatchBag`](#api-uo-unsetcatchbag) — `Command`
- [`UO.UseFromGround`](#api-uo-usefromground) — `Function`
- [`UO.UseOtherPaperdollScroll`](#api-uo-useotherpaperdollscroll) — `Function`
- [`UO.UseProxy`](#api-uo-useproxy) — `Function`
- [`UO.UseRec`](#api-uo-userec) — `Command`
- [`UO.UseSelfPaperdollScroll`](#api-uo-useselfpaperdollscroll) — `Function`
- [`UO.UseVirtue`](#api-uo-usevirtue) — `Function`
- [`UO.Version`](#api-uo-version) — `Command`
- [`val`](#api-val) — `Function`

<a id="api-abs"></a>
### `Abs`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Abs(value: Variant) -> Variant
```

**Описание**

Abs — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicAbs; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi.BasicAbs(value: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = Abs(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicAbs`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicAbs(value: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-asc"></a>
### `ASC`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
ASC(text: String, defaultValue: Integer) -> Integer
ASC(value: String) -> Integer
```

**Описание**

ASC — function, зареєстрований поточним runtime InjectionScript. Параметри: text: String, defaultValue: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.Asc; ARGUMENT CONTRACT -&gt; position 1 text; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 defaultValue; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `text` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |
| `defaultValue` | `Integer` | нет | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 defaultValue; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = ASC('Completed', 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicAsc`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicAsc(value: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApi.Asc`
- `ARGUMENT CONTRACT -> position 1 text; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 defaultValue; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.Asc(text: String, defaultValue: Int32)`

</details>

---

<a id="api-atn"></a>
### `Atn`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Decimal`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Atn(number: Variant) -> Decimal
```

**Описание**

Atn — function, зареєстрований поточним runtime InjectionScript. Параметри: number: Variant. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_20; CALCULATION -&gt; Math.Atan(number), result in radians; ARGUMENT -&gt; position 1 number: tangent value.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `number` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 number: tangent value |

**Пример Yoko Script**

```vb
VAR value = Atn(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_20`
- `CALCULATION -> Math.Atan(number), result in radians`
- `ARGUMENT -> position 1 number: tangent value`
- `RESULT -> arctangent in radians as Decimal`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_20`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-cbool"></a>
### `CBool`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
CBool(value: Variant) -> Integer
```

**Описание**

CBool — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_15; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_15.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = CBool(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_15`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_15`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-cdbl"></a>
### `CDbl`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Decimal`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
CDbl(value: Variant) -> Decimal
```

**Описание**

CDbl — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_11; CONVERSION -&gt; value to Double; ARGUMENT -&gt; position 1 value: numeric or numeric text value.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 value: numeric or numeric text value |

**Пример Yoko Script**

```vb
VAR value = CDbl(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_11`
- `CONVERSION -> value to Double`
- `ARGUMENT -> position 1 value: numeric or numeric text value`
- `RESULT -> Decimal representation`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_11`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-chr"></a>
### `Chr`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Chr(value: Integer) -> String
```

**Описание**

Chr — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicChr; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi.BasicChr(value: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = Chr(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicChr`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicChr(value: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-cint"></a>
### `CInt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
CInt(value: Variant) -> Integer
```

**Описание**

CInt — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_10; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_10.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = CInt(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_10`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_10`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-clng"></a>
### `CLng`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
CLng(value: Variant) -> Integer
```

**Описание**

CLng — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_13; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_13.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = CLng(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_13`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_13`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-contains"></a>
### `contains`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
contains(collection: Variant, flag: Variant) -> Integer
```

**Описание**

contains — function, зареєстрований поточним runtime InjectionScript. Параметри: collection: Variant, flag: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.Contains; ARGUMENT CONTRACT -&gt; position 1 collection; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 flag; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `collection` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 collection; consumed by the registered native delegate in its declared positional order as Variant |
| `flag` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 flag; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = contains(1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.Contains`
- `ARGUMENT CONTRACT -> position 1 collection; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 flag; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.Contains(collection: InjectionValue, flag: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-cos"></a>
### `Cos`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Decimal`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Cos(radians: Variant) -> Decimal
```

**Описание**

Cos — function, зареєстрований поточним runtime InjectionScript. Параметри: radians: Variant. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_18; CALCULATION -&gt; Math.Cos(radians); ARGUMENT -&gt; position 1 radians: angle in radians.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `radians` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 radians: angle in radians |

**Пример Yoko Script**

```vb
VAR value = Cos(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_18`
- `CALCULATION -> Math.Cos(radians)`
- `ARGUMENT -> position 1 radians: angle in radians`
- `RESULT -> cosine as Decimal`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_18`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-csng"></a>
### `CSng`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Decimal`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
CSng(value: Variant) -> Decimal
```

**Описание**

CSng — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_12; CONVERSION -&gt; value to Single-compatible number; ARGUMENT -&gt; position 1 value: numeric or numeric text value.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 value: numeric or numeric text value |

**Пример Yoko Script**

```vb
VAR value = CSng(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_12`
- `CONVERSION -> value to Single-compatible number`
- `ARGUMENT -> position 1 value: numeric or numeric text value`
- `RESULT -> Decimal value with BASIC Single-compatible semantics`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_12`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-cstr"></a>
### `CStr`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
CStr(value: Variant) -> String
```

**Описание**

CStr — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_14; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_14.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = CStr(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_14`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_14`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-exp"></a>
### `Exp`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Decimal`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Exp(power: Variant) -> Decimal
```

**Описание**

Exp — function, зареєстрований поточним runtime InjectionScript. Параметри: power: Variant. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_21; CALCULATION -&gt; Math.Exp(power); ARGUMENT -&gt; position 1 power: exponent of Euler's number.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `power` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 power: exponent of Euler's number |

**Пример Yoko Script**

```vb
VAR value = Exp(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_21`
- `CALCULATION -> Math.Exp(power)`
- `ARGUMENT -> position 1 power: exponent of Euler's number`
- `RESULT -> e raised to power as Decimal`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_21`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-fix"></a>
### `Fix`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Fix(value: Variant) -> Integer
```

**Описание**

Fix — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_9; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_9.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = Fix(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_9`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_9`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-flying"></a>
### `Flying`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Flying() -> Integer
Flying(id: Variant) -> Integer
Flying -> Integer
```

**Описание**

Flying — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Flying(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.Flying(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Flying()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Flying(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Flying(id: InjectionValue)`

</details>

---

<a id="api-frozen"></a>
### `Frozen`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Frozen() -> Integer
Frozen(value: Variant) -> Integer
Frozen -> Integer
```

**Описание**

Frozen — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.Frozen(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-getaltname"></a>
### `GetAltName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetAltName(ObjID: Variant) -> Variant
```

**Описание**

GetAltName — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetAltName"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetAltName(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetAltName"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetAltName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetAltName(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetAltName(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetAltName(Arg(0)));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getautobuydelay"></a>
### `GetAutoBuyDelay`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetAutoBuyDelay() -> Variant
```

**Описание**

GetAutoBuyDelay — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetAutoBuyDelay"]; STATE -&gt; InjectionApiState.AutoBuyDelay.


**Пример Yoko Script**

```vb
VAR value = UO.GetAutoBuyDelay()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetAutoBuyDelay"]`
- `STATE -> InjectionApiState.AutoBuyDelay`
- `BRIDGE CONTRACT -> IApiBridge.GetAutoBuyDelay`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetAutoBuyDelay()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay()`
- `RESULT -> new InjectionValue(value == 0 && state.AutoBuyDelay != 0 ? state.AutoBuyDelay : value)`
- `BRANCH LOGIC -> { int value = bridge.GetAutoBuyDelay(); return new InjectionValue(value == 0 && state.AutoBuyDelay != 0 ? state.AutoBuyDelay : value); }`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getautoselldelay"></a>
### `GetAutoSellDelay`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetAutoSellDelay() -> Variant
```

**Описание**

GetAutoSellDelay — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetAutoSellDelay"]; STATE -&gt; InjectionApiState.AutoSellDelay.


**Пример Yoko Script**

```vb
VAR value = UO.GetAutoSellDelay()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetAutoSellDelay"]`
- `STATE -> InjectionApiState.AutoSellDelay`
- `BRIDGE CONTRACT -> IApiBridge.GetAutoSellDelay`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetAutoSellDelay()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay()`
- `RESULT -> new InjectionValue(value == 0 && state.AutoSellDelay != 0 ? state.AutoSellDelay : value)`
- `BRANCH LOGIC -> { int value = bridge.GetAutoSellDelay(); return new InjectionValue(value == 0 && state.AutoSellDelay != 0 ? state.AutoSellDelay : value); }`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getbuffbarinfo"></a>
### `GetBuffBarInfo`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetBuffBarInfo() -> Variant
```

**Описание**

GetBuffBarInfo — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetBuffBarInfo"]; BRIDGE CONTRACT -&gt; IApiBridge.GetBuffBarInfo.


**Пример Yoko Script**

```vb
VAR value = UO.GetBuffBarInfo()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetBuffBarInfo"]`
- `BRIDGE CONTRACT -> IApiBridge.GetBuffBarInfo`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetBuffBarInfo()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo()`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetBuffBarInfo())`
- `BRANCH LOGIC -> return StringArray(bridge.GetBuffBarInfo());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getcliloc"></a>
### `GetCliloc`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetCliloc(ObjID: Variant) -> Variant
```

**Описание**

GetCliloc — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetCliloc"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetCliloc(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetCliloc"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTooltip`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTooltip(objectId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip(objectId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip(objectId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTooltip(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTooltip(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getclilocbyid"></a>
### `GetClilocByID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetClilocByID(ClilocID: Variant, Params: Variant) -> Variant
```

**Описание**

GetClilocByID — function, зареєстрований поточним runtime InjectionScript. Параметри: ClilocID: Variant, Params: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetClilocByID"]; ARGUMENT -&gt; position 1 ClilocID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ClilocID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ClilocID; read by Arg |
| `Params` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Params; read by StringArrayArg |

**Пример Yoko Script**

```vb
VAR value = UO.GetClilocByID(self, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetClilocByID"]`
- `ARGUMENT -> position 1 ClilocID; read by Arg`
- `ARGUMENT -> position 2 Params; read by StringArrayArg`
- `BRIDGE CONTRACT -> IApiBridge.GetClilocById`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetClilocById(clilocId: Int32, parameters: String[])`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById(clilocId: Int32, parameters: String[])`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById(clilocId: Int32, parameters: String[])`
- `RESULT -> new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getcolor"></a>
### `GetColor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetColor(id: Variant) -> String
```

**Описание**

GetColor — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetColor(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetColor(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetColor(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetColor(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getcontent"></a>
### `GetContent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetContent(ID: Variant) -> Variant
```

**Описание**

GetContent — function, зареєстрований поточним runtime InjectionScript. Параметри: ID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetContent"]; ARGUMENT -&gt; position 1 ID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ID; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.GetContent(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetContent"]`
- `ARGUMENT -> position 1 ID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetContent`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetContent(containerId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent(containerId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent(containerId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetContent(Arg(0)).Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetContent(Arg(0)).Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getdex"></a>
### `GetDex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetDex() -> Integer
GetDex(ObjID: Variant) -> Variant
GetDex -> Integer
```

**Описание**

GetDex — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetDex"]; IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetDex(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__12`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__12`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetDex"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.Dexterity`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Dexterity: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Dexterity()`
- `RESULT -> new InjectionValue(bridge.Dexterity)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Dexterity);`

</details>

---

<a id="api-getdir"></a>
### `GetDir`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetDir() -> Integer
GetDir(id: Integer) -> Integer
GetDir(id: String) -> Integer
GetDir -> Integer
```

**Описание**

GetDir — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetDir(id: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetDir(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDir()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetDir(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDir(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDir(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-geteasyuo"></a>
### `GetEasyUO`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetEasyUO(number: Variant) -> String
```

**Описание**

GetEasyUO — function, зареєстрований поточним runtime InjectionScript. Параметри: number: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 number; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetEasyUO(number: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `number` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 number; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetEasyUO(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 number; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetEasyUO(number: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetEasyUO(number: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO(number: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO(number: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getflags"></a>
### `GetFlags`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFlags(id: Variant) -> Integer
```

**Описание**

GetFlags — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFlags(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.GetFlags(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFlags(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetFlags(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getflying"></a>
### `GetFlying`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFlying() -> Integer
GetFlying(value: Variant) -> Integer
GetFlying -> Integer
```

**Описание**

GetFlying — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetFlying(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-getfrozen"></a>
### `GetFrozen`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetFrozen() -> Integer
GetFrozen(value: Variant) -> Integer
GetFrozen -> Integer
```

**Описание**

GetFrozen — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetFrozen(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-getgraphic"></a>
### `GetGraphic`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetGraphic(id: Integer) -> String
GetGraphic(id: String) -> String
```

**Описание**

GetGraphic — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetGraphic(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-getinfo"></a>
### `GetInfo`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetInfo(arg: String) -> String
```

**Описание**

GetInfo — function, зареєстрований поточним runtime InjectionScript. Параметри: arg: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 arg; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetInfo(arg: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `arg` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 arg; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetInfo('value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 arg; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetInfo(arg: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getint"></a>
### `GetInt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetInt() -> Integer
GetInt(ObjID: Variant) -> Variant
GetInt -> Integer
```

**Описание**

GetInt — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetInt"]; IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetInt(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__11`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__11`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetInt"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.Intelligence`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Intelligence: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Intelligence()`
- `RESULT -> new InjectionValue(bridge.Intelligence)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Intelligence);`

</details>

---

<a id="api-getlocked"></a>
### `GetLocked`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetLocked(id: Variant) -> Integer
```

**Описание**

GetLocked — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetLocked(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.GetLocked(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetLocked(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLocked(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getmapcell"></a>
### `GetMapCell`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMapCell(X: Variant, Y: Variant, WorldNum: Variant) -> Variant
```

**Описание**

GetMapCell — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant, WorldNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMapCell"]; ARGUMENT -&gt; position 1 X; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 WorldNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetMapCell(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMapCell"]`
- `ARGUMENT -> position 1 X; read by Arg`
- `ARGUMENT -> position 2 Y; read by Arg`
- `ARGUMENT -> position 3 WorldNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetLandscapeTile`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `RESULT -> new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2)) .Select(value => new InjectionValue(value)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2)) .Select(value => new InjectionValue(value)).ToArray());`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-getmobile"></a>
### `GetMobile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMobile(ID: Variant) -> Variant
```

**Описание**

GetMobile — function, зареєстрований поточним runtime InjectionScript. Параметри: ID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMobile"]; ARGUMENT -&gt; position 1 ID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ID; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.GetMobile(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMobile"]`
- `ARGUMENT -> position 1 ID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetDir`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetDir(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetHP`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetMaxHP`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetName(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetNotoriety`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetNotoriety(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetX`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetX(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetY`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetY(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetZ`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetZ(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `RESULT -> new InjectionValue(new[] { new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)), new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)), new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id)) })`
- `BRANCH LOGIC -> { int id = Arg(0); return new InjectionValue(new[] { new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)), new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)), new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id)) }); }`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-getmobiles"></a>
### `GetMobiles`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetMobiles() -> Variant
```

**Описание**

GetMobiles — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMobiles"]; BRIDGE CONTRACT -&gt; IApiBridge.GetMobiles.


**Пример Yoko Script**

```vb
VAR value = UO.GetMobiles()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMobiles"]`
- `BRIDGE CONTRACT -> IApiBridge.GetMobiles`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMobiles()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles()`
- `RESULT -> new InjectionValue(bridge.GetMobiles().Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetMobiles().Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-getname"></a>
### `GetName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: String | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetName() -> String
GetName(id: Integer) -> String
GetName(id: String) -> String
GetName(ObjID: Variant) -> Variant
GetName -> String
```

**Описание**

GetName — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetName"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetName(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__39`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetName()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetName(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetName(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetName(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetName"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetName`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetName(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));`

</details>

---

<a id="api-getparalisa"></a>
### `GetParalisa`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetParalisa() -> Integer
GetParalisa(value: Variant) -> Integer
GetParalisa -> Integer
```

**Описание**

GetParalisa — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetParalisa(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-getparalysed"></a>
### `GetParalysed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetParalysed() -> Integer
GetParalysed(value: Variant) -> Integer
GetParalysed -> Integer
```

**Описание**

GetParalysed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetParalysed(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-getparalyzed"></a>
### `GetParalyzed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetParalyzed() -> Integer
GetParalyzed(value: Variant) -> Integer
GetParalyzed -> Integer
```

**Описание**

GetParalyzed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetParalyzed(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-getparent"></a>
### `GetParent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetParent(ObjID: Variant) -> Variant
```

**Описание**

GetParent — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetParent"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetParent(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetParent"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.ContainerOf`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ContainerOf(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf(id: Int32)`
- `RESULT -> new InjectionValue(bridge.ContainerOf(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.ContainerOf(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getprice"></a>
### `GetPrice`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetPrice(ObjID: Variant) -> Variant
```

**Описание**

GetPrice — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetPrice"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetPrice(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetPrice"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetPrice`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetPrice(objectId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice(objectId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice(objectId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetPrice(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetPrice(Arg(0)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-getquantity"></a>
### `GetQuantity`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetQuantity(id: Integer) -> Integer
GetQuantity(id: String) -> Integer
GetQuantity(ObjID: Variant) -> Variant
```

**Описание**

GetQuantity — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetQuantity"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetQuantity(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetQuantity(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetQuantity(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetQuantity(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetQuantity"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetQuantity`
- `RESULT -> new InjectionValue(bridge.GetQuantity(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetQuantity(Arg(0)));`

</details>

---

<a id="api-getquestarrow"></a>
### `GetQuestArrow`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetQuestArrow(point: Variant) -> Variant
```

**Описание**

GetQuestArrow — function, зареєстрований поточним runtime InjectionScript. Параметри: point: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetQuestArrow"]; IGNORED ARGUMENT -&gt; position 1 point; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `point` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | IGNORED ARGUMENT -&gt; position 1 point; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetQuestArrow(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetQuestArrow"]`
- `IGNORED ARGUMENT -> position 1 point; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.GetQuestArrow`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetQuestArrow()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow()`
- `RESULT -> new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getresist"></a>
### `GetResist`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetResist(resistance: Variant) -> Integer
```

**Описание**

GetResist — function, зареєстрований поточним runtime InjectionScript. Параметри: resistance: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.GetResistance; ARGUMENT CONTRACT -&gt; position 1 resistance; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetResistance.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `resistance` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 resistance; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetResist(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetResistance`
- `ARGUMENT CONTRACT -> position 1 resistance; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetResistance`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-getrun"></a>
### `GetRun`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetRun() -> Integer
GetRun(id: Variant) -> Integer
```

**Описание**

GetRun — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetRun(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.GetRun(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetRun()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetRun(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetRun(id: InjectionValue)`

</details>

---

<a id="api-getstatlockstate"></a>
### `GetStatLockState`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStatLockState(statNum: Variant) -> Variant
```

**Описание**

GetStatLockState — function, зареєстрований поточним runtime InjectionScript. Параметри: statNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStatLockState"]; ARGUMENT -&gt; position 1 statNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `statNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 statNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetStatLockState(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStatLockState"]`
- `ARGUMENT -> position 1 statNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetStatLockState`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetStatLockState(stat: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState(stat: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState(stat: Int32)`
- `RESULT -> new InjectionValue(bridge.GetStatLockState(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetStatLockState(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-getstr"></a>
### `GetStr`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetStr() -> Integer
GetStr(ObjID: Variant) -> Variant
GetStr -> Integer
```

**Описание**

GetStr — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStr"]; IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetStr(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__10`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__10`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStr"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.Strength`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Strength: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Strength()`
- `RESULT -> new InjectionValue(bridge.Strength)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Strength);`

</details>

---

<a id="api-getsurfacez"></a>
### `GetSurfaceZ`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetSurfaceZ(X: Variant, Y: Variant, WorldNum: Variant) -> Variant
```

**Описание**

GetSurfaceZ — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant, WorldNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetSurfaceZ"]; ARGUMENT -&gt; position 1 X; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 WorldNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetSurfaceZ(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetSurfaceZ"]`
- `ARGUMENT -> position 1 X; read by Arg`
- `ARGUMENT -> position 2 Y; read by Arg`
- `ARGUMENT -> position 3 WorldNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetSurfaceZ`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetSurfaceZ(x: Int32, y: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ(x: Int32, y: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ(x: Int32, y: Int32, map: Int32)`
- `RESULT -> new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-gettitle"></a>
### `GetTitle`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetTitle(ObjID: Variant) -> Variant
```

**Описание**

GetTitle — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTitle"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTitle(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTitle"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTitle`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTitle(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-gettooltip"></a>
### `GetTooltip`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetTooltip(ObjID: Variant) -> Variant
```

**Описание**

GetTooltip — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTooltip"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTooltip(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTooltip"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTooltip`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTooltip(objectId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip(objectId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip(objectId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTooltip(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTooltip(Arg(0)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-gettooltiprec"></a>
### `GetTooltipRec`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetTooltipRec(ObjID: Variant) -> Variant
```

**Описание**

GetTooltipRec — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTooltipRec"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTooltipRec(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTooltipRec"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTooltipClilocs`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTooltipClilocs(objectId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipClilocs(objectId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipClilocs(objectId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTooltipClilocs(Arg(0)).Select(cliloc => new InjectionValue(cliloc)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTooltipClilocs(Arg(0)).Select(cliloc => new InjectionValue(cliloc)).ToArray());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-getusercodepage"></a>
### `GetUserCodepage`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetUserCodepage() -> Integer
```

**Описание**

GetUserCodepage — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetUserCodepage(); DATA -&gt; script arguments -&gt; ClassicUO GameActions/client state -&gt; server packet or local client action.


**Пример Yoko Script**

```vb
VAR value = UO.GetUserCodepage()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.NativeSubrutineDefinition.Call`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetUserCodepage()`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-getword"></a>
### `GetWord`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
GetWord(value: String, wordIndex: Integer) -> String
GetWord(value: String, wordIndex: Integer, delimiter: String) -> String
```

**Описание**

GetWord — function, зареєстрований поточним runtime InjectionScript. Параметри: value: String, wordIndex: Integer, delimiter: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.GetWord; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 wordIndex; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |
| `wordIndex` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 wordIndex; consumed by the registered native delegate in its declared positional order as Integer |
| `delimiter` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 3 delimiter; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetWord('value', 1, 'value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.GetWord`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 wordIndex; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.GetWord(value: String, wordIndex: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 3 delimiter; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.GetWord(value: String, wordIndex: Int32, delimiter: String)`

</details>

---

<a id="api-hex"></a>
### `Hex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Hex(value: Integer) -> String
```

**Описание**

Hex — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_16; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_16.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = Hex(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_16`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_16`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-instr"></a>
### `InStr`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
InStr(start: Integer, value: String, search: String) -> Integer
InStr(value: String, search: String) -> Integer
```

**Описание**

InStr — function, зареєстрований поточним runtime InjectionScript. Параметри: start: Integer, value: String, search: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicInStr; ARGUMENT CONTRACT -&gt; position 1 start; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 value; consumed by the registered native delegate in its declared positional order as String.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `start` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 2 search; consumed by the registered native delegate in its declared positional order as String |
| `search` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 3 search; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = InStr(1, 'value', 'value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicInStr`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 search; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicInStr(value: String, search: String)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT CONTRACT -> position 1 start; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 value; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 3 search; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicInStr(start: Int32, value: String, search: String)`

</details>

---

<a id="api-instrrev"></a>
### `InStrRev`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
InStrRev(value: String, search: String) -> Integer
```

**Описание**

InStrRev — function, зареєстрований поточним runtime InjectionScript. Параметри: value: String, search: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicInStrRev; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 search; consumed by the registered native delegate in its declared positional order as String.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |
| `search` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 2 search; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = InStrRev('value', 'value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicInStrRev`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 search; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicInStrRev(value: String, search: String)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-int"></a>
### `Int`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Int() -> Integer
Int(value: Variant) -> Integer
Int -> Integer
```

**Описание**

Int — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_8; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Intelligence: Int32.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.Int
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__11`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Int()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Intelligence: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Intelligence()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_8`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`

</details>

---

<a id="api-isflying"></a>
### `IsFlying`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
IsFlying() -> Integer
IsFlying(value: Variant) -> Integer
IsFlying -> Integer
```

**Описание**

IsFlying — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsFlying(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-isfrozen"></a>
### `IsFrozen`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
IsFrozen() -> Integer
IsFrozen(value: Variant) -> Integer
IsFrozen -> Integer
```

**Описание**

IsFrozen — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsFrozen(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-isnumeric"></a>
### `IsNumeric`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
IsNumeric(value: Variant) -> Integer
```

**Описание**

IsNumeric — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicIsNumeric; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi.BasicIsNumeric(value: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = IsNumeric(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicIsNumeric`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicIsNumeric(value: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-isparalysed"></a>
### `IsParalysed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
IsParalysed() -> Integer
IsParalysed(value: Variant) -> Integer
IsParalysed -> Integer
```

**Описание**

IsParalysed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsParalysed(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-isparalyzed"></a>
### `IsParalyzed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
IsParalyzed() -> Integer
IsParalyzed(value: Variant) -> Integer
IsParalyzed -> Integer
```

**Описание**

IsParalyzed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsParalyzed(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-lcase"></a>
### `LCase`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
LCase(value: String) -> String
```

**Описание**

LCase — function, зареєстрований поточним runtime InjectionScript. Параметри: value: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_0; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_0.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = LCase('value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_0`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_0`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-left"></a>
### `left`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
left(str: String, length: Integer) -> String
```

**Описание**

left — function, зареєстрований поточним runtime InjectionScript. Параметри: str: String, length: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InternalSubrutines.Left; ARGUMENT CONTRACT -&gt; position 1 str; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 length; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `str` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 str; consumed by the registered native delegate in its declared positional order as String |
| `length` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 length; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = left('value', 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InternalSubrutines.Left`
- `ARGUMENT CONTRACT -> position 1 str; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 length; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InternalSubrutines.Left`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-len"></a>
### `len`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
len(value: Decimal) -> Integer
len(value: Integer) -> Integer
len(value: String) -> Integer
```

**Описание**

len — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Decimal. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InternalSubrutines.Len; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Decimal; SCRIPT API -&gt; InjectionScript.Runtime.InternalSubrutines.Len.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = len(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InternalSubrutines.Len`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InternalSubrutines.Len`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Decimal`

</details>

---

<a id="api-log"></a>
### `Log`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Decimal`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Log(number: Variant) -> Decimal
```

**Описание**

Log — function, зареєстрований поточним runtime InjectionScript. Параметри: number: Variant. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_22; CALCULATION -&gt; Math.Log(number), number must be positive; ARGUMENT -&gt; position 1 number: positive numeric value.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `number` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 number: positive numeric value |

**Пример Yoko Script**

```vb
VAR value = Log(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_22`
- `CALCULATION -> Math.Log(number), number must be positive`
- `ARGUMENT -> position 1 number: positive numeric value`
- `RESULT -> natural logarithm as Decimal`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_22`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-ltrim"></a>
### `LTrim`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
LTrim(value: String) -> String
```

**Описание**

LTrim — function, зареєстрований поточним runtime InjectionScript. Параметри: value: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_3; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_3.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = LTrim('value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_3`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_3`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-mid"></a>
### `mid`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
mid(str: String, start: Integer, length: Integer) -> String
mid(value: String, start: Integer) -> String
```

**Описание**

mid — function, зареєстрований поточним runtime InjectionScript. Параметри: str: String, start: Integer, length: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InternalSubrutines.Mid; ARGUMENT CONTRACT -&gt; position 1 str; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 start; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `str` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |
| `start` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 start; consumed by the registered native delegate in its declared positional order as Integer |
| `length` | `Integer` | нет | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 3 length; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = mid('value', 1, 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicMid`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 start; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicMid(value: String, start: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InternalSubrutines.Mid`
- `ARGUMENT CONTRACT -> position 1 str; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 3 length; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InternalSubrutines.Mid`

</details>

---

<a id="api-now"></a>
### `Now`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Now() -> Integer
```

**Описание**

Now — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.Now; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi.Now(); DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = Now()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.Now`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.Now()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-paralysed"></a>
### `Paralysed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Paralysed() -> Integer
Paralysed(value: Variant) -> Integer
Paralysed -> Integer
```

**Описание**

Paralysed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.Paralysed(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-paralyzed"></a>
### `Paralyzed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Paralyzed() -> Integer
Paralyzed(value: Variant) -> Integer
Paralyzed -> Integer
```

**Описание**

Paralyzed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.Paralyzed(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-remain"></a>
### `remain`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
remain() -> Integer
```

**Описание**

remain — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.Remain; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi.Remain(); DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = remain()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.Remain`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.Remain()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-replace"></a>
### `Replace`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Replace(value: String, search: String, replacement: String) -> String
```

**Описание**

Replace — function, зареєстрований поточним runtime InjectionScript. Параметри: value: String, search: String, replacement: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicReplace; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 search; consumed by the registered native delegate in its declared positional order as String.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |
| `search` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 2 search; consumed by the registered native delegate in its declared positional order as String |
| `replacement` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 3 replacement; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = Replace('value', 'value', 'value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicReplace`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 search; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 3 replacement; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicReplace(value: String, search: String, replacement: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-rgb"></a>
### `RGB`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
RGB(red: Integer, green: Integer, blue: Integer) -> Integer
```

**Описание**

RGB — function, зареєстрований поточним runtime InjectionScript. Параметри: red: Integer, green: Integer, blue: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicRgb; ARGUMENT CONTRACT -&gt; position 1 red; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 green; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `red` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 red; consumed by the registered native delegate in its declared positional order as Integer |
| `green` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 green; consumed by the registered native delegate in its declared positional order as Integer |
| `blue` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 3 blue; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR value = RGB(1, 1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicRgb`
- `ARGUMENT CONTRACT -> position 1 red; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 green; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 3 blue; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicRgb(red: Int32, green: Int32, blue: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-right"></a>
### `right`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
right(str: String, length: Integer) -> String
```

**Описание**

right — function, зареєстрований поточним runtime InjectionScript. Параметри: str: String, length: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InternalSubrutines.Right; ARGUMENT CONTRACT -&gt; position 1 str; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 length; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `str` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 str; consumed by the registered native delegate in its declared positional order as String |
| `length` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 length; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = right('value', 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InternalSubrutines.Right`
- `ARGUMENT CONTRACT -> position 1 str; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 length; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InternalSubrutines.Right`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-rnd"></a>
### `Rnd`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Decimal`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Rnd() -> Decimal
Rnd(seedMode: Variant) -> Decimal
```

**Описание**

Rnd — function, зареєстрований поточним runtime InjectionScript. Параметри: seedMode: Variant. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_23; CALCULATION -&gt; BASIC-compatible Rnd value; seedMode is accepted for syntax compatibility; ARGUMENT -&gt; position 1 seedMode: BASIC-compatible seed/repetition selector.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `seedMode` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 seedMode: BASIC-compatible seed/repetition selector |

**Пример Yoko Script**

```vb
VAR value = Rnd(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicRnd`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicRnd()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_23`
- `CALCULATION -> BASIC-compatible Rnd value; seedMode is accepted for syntax compatibility`
- `ARGUMENT -> position 1 seedMode: BASIC-compatible seed/repetition selector`
- `RESULT -> pseudo-random Decimal from 0 inclusive to 1 exclusive`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_23`

</details>

---

<a id="api-round"></a>
### `Round`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Decimal | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Round(number: Variant, digits: Variant) -> Decimal
Round(value: Variant) -> Variant
```

**Описание**

Round — function, зареєстрований поточним runtime InjectionScript. Параметри: number: Variant, digits: Variant. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_7; CALCULATION -&gt; BasicRound(number, digits); ARGUMENT -&gt; position 1 number: value to round.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `number` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |
| `digits` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 digits: decimal-place count |

**Пример Yoko Script**

```vb
VAR value = Round(1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicRound`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicRound(value: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_7`
- `CALCULATION -> BasicRound(number, digits)`
- `ARGUMENT -> position 1 number: value to round`
- `ARGUMENT -> position 2 digits: decimal-place count`
- `RESULT -> rounded Decimal value`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicRound(value: InjectionValue, digits: Int32)`

</details>

---

<a id="api-rtrim"></a>
### `RTrim`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
RTrim(value: String) -> String
```

**Описание**

RTrim — function, зареєстрований поточним runtime InjectionScript. Параметри: value: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_4; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_4.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = RTrim('value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_4`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_4`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-sgn"></a>
### `Sgn`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Sgn(value: Variant) -> Integer
```

**Описание**

Sgn — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicSgn; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi.BasicSgn(value: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = Sgn(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicSgn`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicSgn(value: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-sin"></a>
### `Sin`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Decimal`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Sin(radians: Variant) -> Decimal
```

**Описание**

Sin — function, зареєстрований поточним runtime InjectionScript. Параметри: radians: Variant. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_17; CALCULATION -&gt; Math.Sin(radians); ARGUMENT -&gt; position 1 radians: angle in radians.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `radians` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 radians: angle in radians |

**Пример Yoko Script**

```vb
VAR value = Sin(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_17`
- `CALCULATION -> Math.Sin(radians)`
- `ARGUMENT -> position 1 radians: angle in radians`
- `RESULT -> sine as Decimal`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_17`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-sleep"></a>
### `sleep`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
sleep(ms: Integer)
```

**Описание**

sleep — command, зареєстрований поточним runtime InjectionScript. Параметри: ms: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.Wait; ARGUMENT CONTRACT -&gt; position 1 ms; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi.Wait.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ms` | `Integer` | да | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT CONTRACT -&gt; position 1 ms; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
sleep(3000)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.Wait`
- `ARGUMENT CONTRACT -> position 1 ms; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.Wait`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-space"></a>
### `Space`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Space(count: Integer) -> String
```

**Описание**

Space — function, зареєстрований поточним runtime InjectionScript. Параметри: count: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_5; ARGUMENT CONTRACT -&gt; position 1 count; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_5.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `count` | `Integer` | да | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT CONTRACT -&gt; position 1 count; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = Space(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_5`
- `ARGUMENT CONTRACT -> position 1 count; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_5`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-sqr"></a>
### `Sqr`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Decimal`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Sqr(number: Variant) -> Decimal
```

**Описание**

Sqr — function, зареєстрований поточним runtime InjectionScript. Параметри: number: Variant. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_6; CALCULATION -&gt; Math.Sqrt(BasicDouble(number)); ARGUMENT -&gt; position 1 number: non-negative numeric value.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `number` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 number: non-negative numeric value |

**Пример Yoko Script**

```vb
VAR value = Sqr(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_6`
- `CALCULATION -> Math.Sqrt(BasicDouble(number))`
- `ARGUMENT -> position 1 number: non-negative numeric value`
- `RESULT -> square root as Decimal`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_6`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-str"></a>
### `str`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Str() -> Integer
str(value: Decimal) -> String
str(value: Integer) -> String
str(value: String) -> String
Str -> Integer
```

**Описание**

str — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Decimal. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InternalSubrutines.Str; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Decimal; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Strength: Int32.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Integer` | нет | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR value = UO.Str
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__10`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Str()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Strength: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Strength()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InternalSubrutines.Str`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Decimal`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`

</details>

---

<a id="api-strcomp"></a>
### `StrComp`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
StrComp(left: String, right: String) -> Integer
```

**Описание**

StrComp — function, зареєстрований поточним runtime InjectionScript. Параметри: left: String, right: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicStrComp; ARGUMENT CONTRACT -&gt; position 1 left; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 right; consumed by the registered native delegate in its declared positional order as String.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `left` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 left; consumed by the registered native delegate in its declared positional order as String |
| `right` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 2 right; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = StrComp('value', 'value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicStrComp`
- `ARGUMENT CONTRACT -> position 1 left; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 right; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicStrComp(left: String, right: String)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-string"></a>
### `String`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
String(count: Integer, characterCode: Integer) -> String
String(count: Integer, value: String) -> String
```

**Описание**

String — function, зареєстрований поточним runtime InjectionScript. Параметри: count: Integer, characterCode: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.BasicString; ARGUMENT CONTRACT -&gt; position 1 count; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 characterCode; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `count` | `Integer` | да | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT CONTRACT -&gt; position 1 count; consumed by the registered native delegate in its declared positional order as Integer |
| `characterCode` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 value; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = String(1, 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.BasicString`
- `ARGUMENT CONTRACT -> position 1 count; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 value; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicString(count: Int32, value: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.BasicString(count: Int32, characterCode: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT CONTRACT -> position 2 characterCode; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-tan"></a>
### `Tan`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Decimal`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Tan(radians: Variant) -> Decimal
```

**Описание**

Tan — function, зареєстрований поточним runtime InjectionScript. Параметри: radians: Variant. Повертає: Decimal. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_19; CALCULATION -&gt; Math.Tan(radians); ARGUMENT -&gt; position 1 radians: angle in radians.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `radians` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 radians: angle in radians |

**Пример Yoko Script**

```vb
VAR value = Tan(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_19`
- `CALCULATION -> Math.Tan(radians)`
- `ARGUMENT -> position 1 radians: angle in radians`
- `RESULT -> tangent as Decimal`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_19`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-trim"></a>
### `Trim`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
Trim(value: String) -> String
```

**Описание**

Trim — function, зареєстрований поточним runtime InjectionScript. Параметри: value: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_2; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_2.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = Trim('value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_2`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_2`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-ucase"></a>
### `UCase`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UCase(value: String) -> String
```

**Описание**

UCase — function, зареєстрований поточним runtime InjectionScript. Параметри: value: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_1; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_1.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UCase('value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_1`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi+<>c.<Register>b__8_1`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-adddir"></a>
### `UO.AddDir`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddDir(directions: Variant)
```

**Описание**

UO.AddDir — command, зареєстрований поточним runtime InjectionScript. Параметри: directions: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["AddDir"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `directions` | `Variant` | да | — | 0=N \| 1=NE \| 2=E \| 3=SE \| 4=S \| 5=SW \| 6=W \| 7=NW | ARGUMENT -&gt; position 1 directions: consumed by the AddDir branch |

**Пример Yoko Script**

```vb
UO.AddDir(0)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["AddDir"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 directions: consumed by the AddDir branch`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-addfigure"></a>
### `UO.AddFigure`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddFigure(Figure: Variant) -> Variant
```

**Описание**

UO.AddFigure — function, зареєстрований поточним runtime InjectionScript. Параметри: Figure: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["AddFigure"]; ARGUMENT -&gt; position 1 Figure; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Figure` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Figure; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.AddFigure(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AddFigure"]`
- `ARGUMENT -> position 1 Figure; read by Text`
- `STATE -> InjectionApiState.MapFigures`
- `STATE -> InjectionApiState.NextMapFigureId`
- `RESULT -> new InjectionValue(id)`
- `BRANCH LOGIC -> { int id = state.NextMapFigureId++; state.MapFigures[id] = Text(0); return new InjectionValue(id); }`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-addgate"></a>
### `UO.AddGate`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AddGate(bookSerial: Variant)
```

**Описание**

UO.AddGate — command, зареєстрований поточним runtime InjectionScript. Параметри: bookSerial: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["AddGate"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `bookSerial` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 bookSerial: consumed by the AddGate branch |

**Пример Yoko Script**

```vb
UO.AddGate(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["AddGate"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 bookSerial: consumed by the AddGate branch`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-alarm"></a>
### `UO.Alarm`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Alarm() -> Variant
```

**Описание**

UO.Alarm — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Alarm"]; ARGUMENT -&gt; position 1 arg1; read by Text.


**Пример Yoko Script**

```vb
VAR value = UO.Alarm()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Alarm"]`
- `ARGUMENT -> position 1 arg1; read by Text`
- `CALL -> InjectionApiUO.SystemMessage`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-alwaysrun"></a>
### `UO.AlwaysRun`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AlwaysRun() -> Integer
UO.AlwaysRun(enabled: Integer)
```

**Описание**

UO.AlwaysRun — command, зареєстрований поточним runtime InjectionScript. Параметри: enabled: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.AlwaysRun; ARGUMENT CONTRACT -&gt; position 1 enabled; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.AlwaysRun(enabled: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `enabled` | `Integer` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT CONTRACT -&gt; position 1 enabled; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.AlwaysRun(TRUE)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.AlwaysRun`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.AlwaysRun()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.AlwaysRun()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 enabled; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.AlwaysRun(enabled: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.AlwaysRun(enabled: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun(enabled: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun(enabled: Int32)`

</details>

---

<a id="api-uo-apinameexists"></a>
### `UO.ApiNameExists`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ApiNameExists(name: String) -> Integer
```

**Описание**

UO.ApiNameExists — function, зареєстрований поточним runtime InjectionScript. Параметри: name: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ApiNameExists; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.ApiNameExists(name: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.ApiNameExists('savedObject')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ApiNameExists`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ApiNameExists(name: String)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-apiparameterexists"></a>
### `UO.ApiParameterExists`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ApiParameterExists(name: String) -> Integer
```

**Описание**

UO.ApiParameterExists — function, зареєстрований поточним runtime InjectionScript. Параметри: name: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ApiParameterExists; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.ApiParameterExists(name: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.ApiParameterExists('savedObject')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ApiParameterExists(name: String)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-apisignatureexists"></a>
### `UO.ApiSignatureExists`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ApiSignatureExists(name: String, argumentCount: Integer) -> Integer
```

**Описание**

UO.ApiSignatureExists — function, зареєстрований поточним runtime InjectionScript. Параметри: name: String, argumentCount: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 argumentCount; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |
| `argumentCount` | `Integer` | да | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT CONTRACT -&gt; position 2 argumentCount; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.ApiSignatureExists('savedObject', 1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 argumentCount; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists(name: String, argumentCount: Int32)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-arm"></a>
### `UO.Arm`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Arm(name: String)
```

**Описание**

UO.Arm — command, зареєстрований поточним runtime InjectionScript. Параметри: name: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Arm; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Arm(name: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.Arm('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Arm`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Arm(name: String)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-autobuy"></a>
### `UO.AutoBuy`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AutoBuy(ItemType: Variant, ItemColor: Variant, Quantity: Variant) -> Variant
```

**Описание**

UO.AutoBuy — function, зареєстрований поточним runtime InjectionScript. Параметри: ItemType: Variant, ItemColor: Variant, Quantity: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["AutoBuy"]; ARGUMENT -&gt; position 1 ItemType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ItemType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 ItemType; read by Arg |
| `ItemColor` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 ItemColor; read by Arg |
| `Quantity` | `Variant` | да | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT -&gt; position 3 Quantity; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.AutoBuy(0x0F43, -1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AutoBuy"]`
- `ARGUMENT -> position 1 ItemType; read by Arg`
- `ARGUMENT -> position 2 ItemColor; read by Arg`
- `ARGUMENT -> position 3 Quantity; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.SetAutoBuyRule`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetAutoBuyRule(type: Int32, color: Int32, quantity: Int32, maxPrice: Int32, name: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule(type: Int32, color: Int32, quantity: Int32, maxPrice: Int32, name: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule(type: Int32, color: Int32, quantity: Int32, maxPrice: Int32, name: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-autobuyex"></a>
### `UO.AutoBuyEx`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AutoBuyEx(ItemType: Variant, ItemColor: Variant, Quantity: Variant, Price: Variant, Name: Variant) -> Variant
```

**Описание**

UO.AutoBuyEx — function, зареєстрований поточним runtime InjectionScript. Параметри: ItemType: Variant, ItemColor: Variant, Quantity: Variant, Price: Variant, Name: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["AutoBuyEx"]; ARGUMENT -&gt; position 1 ItemType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ItemType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 ItemType; read by Arg |
| `ItemColor` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 ItemColor; read by Arg |
| `Quantity` | `Variant` | да | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT -&gt; position 3 Quantity; read by Arg |
| `Price` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 4 Price; read by Arg |
| `Name` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 Name; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.AutoBuyEx(0x0F43, -1, 1, 1, 'savedObject')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AutoBuyEx"]`
- `ARGUMENT -> position 1 ItemType; read by Arg`
- `ARGUMENT -> position 2 ItemColor; read by Arg`
- `ARGUMENT -> position 3 Quantity; read by Arg`
- `ARGUMENT -> position 4 Price; read by Arg`
- `ARGUMENT -> position 5 Name; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.SetAutoBuyRule`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetAutoBuyRule(type: Int32, color: Int32, quantity: Int32, maxPrice: Int32, name: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule(type: Int32, color: Int32, quantity: Int32, maxPrice: Int32, name: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule(type: Int32, color: Int32, quantity: Int32, maxPrice: Int32, name: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-autosell"></a>
### `UO.AutoSell`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.AutoSell(ItemType: Variant, ItemColor: Variant, Quantity: Variant) -> Variant
```

**Описание**

UO.AutoSell — function, зареєстрований поточним runtime InjectionScript. Параметри: ItemType: Variant, ItemColor: Variant, Quantity: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["AutoSell"]; ARGUMENT -&gt; position 1 ItemType; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ItemType` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 ItemType; read by Arg |
| `ItemColor` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 ItemColor; read by Arg |
| `Quantity` | `Variant` | да | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT -&gt; position 3 Quantity; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.AutoSell(0x0F43, -1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["AutoSell"]`
- `ARGUMENT -> position 1 ItemType; read by Arg`
- `ARGUMENT -> position 2 ItemColor; read by Arg`
- `ARGUMENT -> position 3 Quantity; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.SetAutoSellRule`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetAutoSellRule(type: Int32, color: Int32, quantity: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule(type: Int32, color: Int32, quantity: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule(type: Int32, color: Int32, quantity: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-bandageself"></a>
### `UO.BandageSelf`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.BandageSelf()
```

**Описание**

UO.BandageSelf — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.BandageSelf; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.BandageSelf(); DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR serial = UO.BandageSelf()
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.BandageSelf`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.BandageSelf()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-booksetheader"></a>
### `UO.BookSetHeader`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.BookSetHeader(Title: Variant, Author: Variant) -> Variant
```

**Описание**

UO.BookSetHeader — function, зареєстрований поточним runtime InjectionScript. Параметри: Title: Variant, Author: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["BookSetHeader"]; ARGUMENT -&gt; position 1 Title; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Title` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Title; read by Text |
| `Author` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Author; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.BookSetHeader(1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["BookSetHeader"]`
- `ARGUMENT -> position 1 Title; read by Text`
- `ARGUMENT -> position 2 Author; read by Text`
- `STATE -> InjectionApiState.BookAuthor`
- `STATE -> InjectionApiState.BookTitle`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.BookTitle = Text(0); state.BookAuthor = Text(1); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-bow"></a>
### `UO.Bow`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Bow() -> Variant
```

**Описание**

UO.Bow — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Bow"]; BRIDGE CONTRACT -&gt; IApiBridge.Bow.


**Пример Yoko Script**

```vb
VAR value = UO.Bow()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Bow"]`
- `BRIDGE CONTRACT -> IApiBridge.Bow`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Bow()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.Bow(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-boxhack"></a>
### `UO.BoxHack`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.BoxHack()
```

**Описание**

UO.BoxHack — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["BoxHack"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.BoxHack()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["BoxHack"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-buy"></a>
### `UO.Buy`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Buy(type: Variant)
UO.Buy(type: Variant, color: Variant)
UO.Buy(type: Variant, color: Variant, quantity: Variant)
UO.Buy(type: Variant, color: Variant, quantity: Variant, maxPrice: Variant)
UO.Buy(type: Variant, color: Variant, quantity: Variant, maxPrice: Variant, name: Variant)
```

**Описание**

UO.Buy — command, зареєстрований поточним runtime InjectionScript. Параметри: type: Variant, color: Variant, quantity: Variant, maxPrice: Variant, name: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Buy"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT -&gt; position 1 type: consumed by the Buy branch |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 2 color: consumed by the Buy branch |
| `quantity` | `Variant` | нет | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT -&gt; position 3 quantity: consumed by the Buy branch |
| `maxPrice` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 4 maxPrice: consumed by the Buy branch |
| `name` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 5 name: consumed by the Buy branch |

**Пример Yoko Script**

```vb
UO.Buy(0x0F43, -1, 1, 1, 'savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Buy"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 type: consumed by the Buy branch`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT -> position 2 color: consumed by the Buy branch`
- `ARGUMENT -> position 3 quantity: consumed by the Buy branch`
- `ARGUMENT -> position 4 maxPrice: consumed by the Buy branch`
- `ARGUMENT -> position 5 name: consumed by the Buy branch`

</details>

---

<a id="api-uo-canchangename"></a>
### `UO.CanChangeName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CanChangeName(id: Variant) -> Integer
```

**Описание**

UO.CanChangeName — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.CanChangeName; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.CanChangeName(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.CanChangeName(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.CanChangeName`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CanChangeName(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CanChangeName(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-checklag"></a>
### `UO.CheckLag`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CheckLag(timeoutMS: Variant) -> Variant
```

**Описание**

UO.CheckLag — function, зареєстрований поточним runtime InjectionScript. Параметри: timeoutMS: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CheckLag"]; IGNORED ARGUMENT -&gt; position 1 timeoutMS; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `timeoutMS` | `Variant` | да | — | non-negative milliseconds; 3000 = 3 seconds | IGNORED ARGUMENT -&gt; position 1 timeoutMS; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.CheckLag(3000)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CheckLag"]`
- `IGNORED ARGUMENT -> position 1 timeoutMS; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.IsOnline`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsOnline()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline()`
- `RESULT -> new InjectionValue(bridge.IsOnline() != 0 ? 1 : 0)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.IsOnline() != 0 ? 1 : 0);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-checklos"></a>
### `UO.CheckLOS`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CheckLOS(Xfrom: Variant, Yfrom: Variant, Zfrom: Variant, Xto: Variant, Yto: Variant, Zto: Variant, WorldNum: Variant) -> Variant
```

**Описание**

UO.CheckLOS — function, зареєстрований поточним runtime InjectionScript. Параметри: Xfrom: Variant, Yfrom: Variant, Zfrom: Variant, Xto: Variant, Yto: Variant, Zto: Variant, WorldNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["CheckLOS"]; ARGUMENT -&gt; position 1 Xfrom; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xfrom` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xfrom; read by Arg |
| `Yfrom` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Yfrom; read by Arg |
| `Zfrom` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 3 Zfrom; read by Arg |
| `Xto` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 4 Xto; read by Arg |
| `Yto` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 5 Yto; read by Arg |
| `Zto` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 6 Zto; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 7 WorldNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.CheckLOS(1, 1, 1, 1, 1, 1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["CheckLOS"]`
- `ARGUMENT -> position 1 Xfrom; read by Arg`
- `ARGUMENT -> position 2 Yfrom; read by Arg`
- `ARGUMENT -> position 3 Zfrom; read by Arg`
- `ARGUMENT -> position 4 Xto; read by Arg`
- `ARGUMENT -> position 5 Yto; read by Arg`
- `ARGUMENT -> position 6 Zto; read by Arg`
- `ARGUMENT -> position 7 WorldNum; read by Arg`
- `CALL -> InjectionApiUO.CheckPortableLineOfSight`
- `RESULT -> new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0)`
- `BRANCH LOGIC -> return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-circletrans"></a>
### `UO.CircleTrans`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled: Integer)
```

**Описание**

UO.CircleTrans — command, зареєстрований поточним runtime InjectionScript. Параметри: enabled: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.CircleTrans; ARGUMENT CONTRACT -&gt; position 1 enabled; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.CircleTrans(enabled: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `enabled` | `Integer` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT CONTRACT -&gt; position 1 enabled; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.CircleTrans(TRUE)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.CircleTrans`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CircleTrans()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CircleTrans()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 enabled; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.CircleTrans(enabled: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CircleTrans(enabled: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans(enabled: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans(enabled: Int32)`

</details>

---

<a id="api-uo-clearfigures"></a>
### `UO.ClearFigures`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearFigures() -> Variant
```

**Описание**

UO.ClearFigures — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearFigures"]; STATE -&gt; InjectionApiState.MapFigures.


**Пример Yoko Script**

```vb
VAR value = UO.ClearFigures()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearFigures"]`
- `STATE -> InjectionApiState.MapFigures`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.MapFigures.Clear(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-clearinfowindow"></a>
### `UO.ClearInfoWindow`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ClearInfoWindow() -> Variant
```

**Описание**

UO.ClearInfoWindow — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ClearInfoWindow"]; BRIDGE CONTRACT -&gt; IApiBridge.TextClear.


**Пример Yoko Script**

```vb
VAR value = UO.ClearInfoWindow()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ClearInfoWindow"]`
- `BRIDGE CONTRACT -> IApiBridge.TextClear`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TextClear()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.TextClear(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-closeuo"></a>
### `UO.CloseUO`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.CloseUO()
```

**Описание**

UO.CloseUO — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["CloseUO"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.CloseUO()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["CloseUO"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-concolor"></a>
### `UO.ConColor`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ConColor(color: Variant)
```

**Описание**

UO.ConColor — command, зареєстрований поточним runtime InjectionScript. Параметри: color: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ConColor; ARGUMENT CONTRACT -&gt; position 1 color; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.ConColor(color: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `color` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 1 color; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.ConColor(-1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ConColor`
- `ARGUMENT CONTRACT -> position 1 color; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ConColor(color: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-connect"></a>
### `UO.Connect`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Connect() -> Variant
```

**Описание**

UO.Connect — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Connect"]; BRIDGE CONTRACT -&gt; IApiBridge.ConnectClient.


**Пример Yoko Script**

```vb
VAR value = UO.Connect()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Connect"]`
- `BRIDGE CONTRACT -> IApiBridge.ConnectClient`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ConnectClient()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.ConnectClient(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-consoleentryreply"></a>
### `UO.ConsoleEntryReply`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ConsoleEntryReply(Text: Variant) -> Variant
```

**Описание**

UO.ConsoleEntryReply — function, зареєстрований поточним runtime InjectionScript. Параметри: Text: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ConsoleEntryReply"]; ARGUMENT -&gt; position 1 Text; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Text; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.ConsoleEntryReply('Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ConsoleEntryReply"]`
- `ARGUMENT -> position 1 Text; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.ReplyServerPrompt`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ReplyServerPrompt(text: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt(text: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt(text: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-consoleentryunicodereply"></a>
### `UO.ConsoleEntryUnicodeReply`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ConsoleEntryUnicodeReply(Text: Variant) -> Variant
```

**Описание**

UO.ConsoleEntryUnicodeReply — function, зареєстрований поточним runtime InjectionScript. Параметри: Text: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ConsoleEntryUnicodeReply"]; ARGUMENT -&gt; position 1 Text; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Text` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Text; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.ConsoleEntryUnicodeReply('Completed')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ConsoleEntryUnicodeReply"]`
- `ARGUMENT -> position 1 Text; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.ReplyServerPrompt`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ReplyServerPrompt(text: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt(text: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt(text: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-convertintegertoflags"></a>
### `UO.ConvertIntegerToFlags`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ConvertIntegerToFlags(Group: Variant, Value: Variant) -> Variant
```

**Описание**

UO.ConvertIntegerToFlags — function, зареєстрований поточним runtime InjectionScript. Параметри: Group: Variant, Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ConvertIntegerToFlags"]; ARGUMENT -&gt; position 1 Group; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Group` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Group; read by Arg |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.ConvertIntegerToFlags(1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ConvertIntegerToFlags"]`
- `ARGUMENT -> position 1 Group; read by Arg`
- `ARGUMENT -> position 2 Value; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.ConvertTileFlags`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ConvertTileFlags(group: Int32, value: Int64)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags(group: Int32, value: Int64)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags(group: Int32, value: Int64)`
- `RESULT -> new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1)) .Select(flag => new InjectionValue(flag)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1)) .Select(flag => new InjectionValue(flag)).ToArray());`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-disarm"></a>
### `UO.Disarm`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Disarm() -> Integer
```

**Описание**

UO.Disarm — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Disarm; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Disarm(); DATA -&gt; InjectionScript runtime state and the persistent Yoko character/profile store.


**Пример Yoko Script**

```vb
VAR value = UO.Disarm()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Disarm`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Disarm()`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-disconnect"></a>
### `UO.Disconnect`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Disconnect() -> Variant
```

**Описание**

UO.Disconnect — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Disconnect"]; BRIDGE CONTRACT -&gt; IApiBridge.DisconnectClient.


**Пример Yoko Script**

```vb
VAR value = UO.Disconnect()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Disconnect"]`
- `BRIDGE CONTRACT -> IApiBridge.DisconnectClient`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.DisconnectClient()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.DisconnectClient(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-dismount"></a>
### `UO.Dismount`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Dismount()
```

**Описание**

UO.Dismount — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Dismount"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.Dismount()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Dismount"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-dist"></a>
### `UO.Dist`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Dist(Xfrom: Variant, Yfrom: Variant, Xto: Variant, Yto: Variant) -> Variant
```

**Описание**

UO.Dist — function, зареєстрований поточним runtime InjectionScript. Параметри: Xfrom: Variant, Yfrom: Variant, Xto: Variant, Yto: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Dist"]; ARGUMENT -&gt; position 1 Xfrom; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Xfrom` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 Xfrom; read by Arg |
| `Yfrom` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | IGNORED ARGUMENT -&gt; position 2 Yfrom; accepted by this overload but not consumed by its current runtime branch |
| `Xto` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | IGNORED ARGUMENT -&gt; position 3 Xto; accepted by this overload but not consumed by its current runtime branch |
| `Yto` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | IGNORED ARGUMENT -&gt; position 4 Yto; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.Dist(1, 1, 1, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Dist"]`
- `ARGUMENT -> position 1 Xfrom; read by Arg`
- `IGNORED ARGUMENT -> position 2 Yfrom; accepted by this overload but not consumed by its current runtime branch`
- `IGNORED ARGUMENT -> position 3 Xto; accepted by this overload but not consumed by its current runtime branch`
- `IGNORED ARGUMENT -> position 4 Yto; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.GetDistance`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetDistance(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetDistance(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetDistance(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-drag"></a>
### `UO.Drag`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Drag(fromX: Integer, fromY: Integer, toX: Integer, toY: Integer)
```

**Описание**

UO.Drag — command, зареєстрований поточним runtime InjectionScript. Параметри: fromX: Integer, fromY: Integer, toX: Integer, toY: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Drag; ARGUMENT CONTRACT -&gt; position 1 fromX; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 fromY; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `fromX` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 fromX; consumed by the registered native delegate in its declared positional order as Integer |
| `fromY` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 fromY; consumed by the registered native delegate in its declared positional order as Integer |
| `toX` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 3 toX; consumed by the registered native delegate in its declared positional order as Integer |
| `toY` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 4 toY; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.Drag(1, 1, 1, 1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Drag`
- `ARGUMENT CONTRACT -> position 1 fromX; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 2 fromY; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 3 toX; consumed by the registered native delegate in its declared positional order as Integer`
- `ARGUMENT CONTRACT -> position 4 toY; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Drag(fromX: Int32, fromY: Int32, toX: Int32, toY: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Drag(fromX: Int32, fromY: Int32, toX: Int32, toY: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag(fromX: Int32, fromY: Int32, toX: Int32, toY: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag(fromX: Int32, fromY: Int32, toX: Int32, toY: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-dump"></a>
### `UO.Dump`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Dump()
UO.Dump(object: Variant)
```

**Описание**

UO.Dump — command, зареєстрований поточним runtime InjectionScript. Параметри: object: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Dump"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `object` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 object: consumed by the Dump branch |

**Пример Yoko Script**

```vb
UO.Dump(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Dump"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 object: consumed by the Dump branch`

</details>

---

<a id="api-uo-dye"></a>
### `UO.Dye`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Dye(dyeObject: Variant)
UO.Dye(dyeObject: Variant, target: Variant)
```

**Описание**

UO.Dye — command, зареєстрований поточним runtime InjectionScript. Параметри: dyeObject: Variant, target: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Dye"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `dyeObject` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 dyeObject: consumed by the Dye branch |
| `target` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 target: consumed by the Dye branch |

**Пример Yoko Script**

```vb
UO.Dye(self, self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Dye"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 dyeObject: consumed by the Dye branch`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 2 target: consumed by the Dye branch`

</details>

---

<a id="api-uo-emoteaction"></a>
### `UO.EmoteAction`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.EmoteAction(action: Variant)
```

**Описание**

UO.EmoteAction — command, зареєстрований поточним runtime InjectionScript. Параметри: action: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["EmoteAction"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `action` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 action: consumed by the EmoteAction branch |

**Пример Yoko Script**

```vb
UO.EmoteAction(1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["EmoteAction"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 action: consumed by the EmoteAction branch`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.EmoteAction(action: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction(action: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction(action: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-euo2id"></a>
### `UO.EUO2ID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.EUO2ID(EUO: Variant) -> Variant
```

**Описание**

UO.EUO2ID — function, зареєстрований поточним runtime InjectionScript. Параметри: EUO: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["EUO2ID"]; ARGUMENT -&gt; position 1 EUO; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `EUO` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 EUO; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.EUO2ID(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["EUO2ID"]`
- `ARGUMENT -> position 1 EUO; read by Text`
- `CALL -> InjectionApiUO.DecodeEasyUoId`
- `RESULT -> new InjectionValue(DecodeEasyUoId(Text(0)))`
- `BRANCH LOGIC -> return new InjectionValue(DecodeEasyUoId(Text(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-euo2inj"></a>
### `UO.EUO2Inj`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.EUO2Inj(easyValue: Variant) -> String
```

**Описание**

UO.EUO2Inj — function, зареєстрований поточним runtime InjectionScript. Параметри: easyValue: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.EUO2Inj; ARGUMENT CONTRACT -&gt; position 1 easyValue; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.EUO2Inj(easyValue: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `easyValue` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 easyValue; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.EUO2Inj(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.EUO2Inj`
- `ARGUMENT CONTRACT -> position 1 easyValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.EUO2Inj(easyValue: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-exists"></a>
### `UO.Exists`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Exists(id: Integer) -> Integer
UO.Exists(id: String) -> Integer
```

**Описание**

UO.Exists — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Exists; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Exists(id: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.Exists(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Exists`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Exists(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Exists(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Exists(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists(id: Int32)`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`

</details>

---

<a id="api-uo-extendedinfo"></a>
### `UO.ExtendedInfo`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ExtendedInfo() -> Variant
```

**Описание**

UO.ExtendedInfo — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ExtendedInfo"]; BRIDGE CONTRACT -&gt; IApiBridge.ClientPath.


**Пример Yoko Script**

```vb
VAR value = UO.ExtendedInfo()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ExtendedInfo"]`
- `BRIDGE CONTRACT -> IApiBridge.ClientPath`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClientPath: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_ClientPath()`
- `BRIDGE CONTRACT -> IApiBridge.CurrentProfilePath`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CurrentProfilePath: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_CurrentProfilePath()`
- `BRIDGE CONTRACT -> IApiBridge.GameServerAddress`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GameServerAddress: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_GameServerAddress()`
- `BRIDGE CONTRACT -> IApiBridge.GameServerPort`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GameServerPort: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_GameServerPort()`
- `RESULT -> new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) })`
- `BRANCH LOGIC -> return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-fillinfowindow"></a>
### `UO.FillInfoWindow`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FillInfoWindow(S: Variant) -> Variant
```

**Описание**

UO.FillInfoWindow — function, зареєстрований поточним runtime InjectionScript. Параметри: S: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["FillInfoWindow"]; ARGUMENT -&gt; position 1 S; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `S` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 S; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.FillInfoWindow(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FillInfoWindow"]`
- `ARGUMENT -> position 1 S; read by Text`
- `CALL -> InjectionApiUO.SystemMessage`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> SystemMessage(Text(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-fillnewwindow"></a>
### `UO.FillNewWindow`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FillNewWindow(S: Variant) -> Variant
```

**Описание**

UO.FillNewWindow — function, зареєстрований поточним runtime InjectionScript. Параметри: S: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["FillNewWindow"]; ARGUMENT -&gt; position 1 S; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `S` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 S; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.FillNewWindow(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FillNewWindow"]`
- `ARGUMENT -> position 1 S; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.TextClear`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TextClear()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear()`
- `BRIDGE CONTRACT -> IApiBridge.TextOpen`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TextOpen()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen()`
- `BRIDGE CONTRACT -> IApiBridge.TextPrint`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.TextPrint(text: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint(text: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint(text: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-filterspeech"></a>
### `UO.FilterSpeech`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FilterSpeech()
UO.FilterSpeech(enabled: Variant)
```

**Описание**

UO.FilterSpeech — command, зареєстрований поточним runtime InjectionScript. Параметри: enabled: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["FilterSpeech"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `enabled` | `Variant` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 enabled: consumed by the FilterSpeech branch |

**Пример Yoko Script**

```vb
UO.FilterSpeech(TRUE)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["FilterSpeech"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 enabled: consumed by the FilterSpeech branch`

</details>

---

<a id="api-uo-filterweather"></a>
### `UO.FilterWeather`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FilterWeather()
UO.FilterWeather(enabled: Variant)
```

**Описание**

UO.FilterWeather — command, зареєстрований поточним runtime InjectionScript. Параметри: enabled: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["FilterWeather"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `enabled` | `Variant` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 enabled: consumed by the FilterWeather branch |

**Пример Yoko Script**

```vb
UO.FilterWeather(TRUE)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["FilterWeather"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 enabled: consumed by the FilterWeather branch`

</details>

---

<a id="api-uo-fixtalk"></a>
### `UO.FixTalk`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FixTalk()
```

**Описание**

UO.FixTalk — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["FixTalk"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.FixTalk()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["FixTalk"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-flying"></a>
### `UO.Flying`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Flying() -> Integer
UO.Flying(id: Variant) -> Integer
UO.Flying -> Integer
```

**Описание**

Flying — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Flying(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.Flying(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Flying`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Flying()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Flying(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Flying(id: InjectionValue)`

</details>

---

<a id="api-uo-fontcolor"></a>
### `UO.FontColor`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FontColor(color: Variant)
```

**Описание**

UO.FontColor — command, зареєстрований поточним runtime InjectionScript. Параметри: color: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["FontColor"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `color` | `Variant` | да | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT -&gt; position 1 color: consumed by the FontColor branch |

**Пример Yoko Script**

```vb
UO.FontColor(-1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["FontColor"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 color: consumed by the FontColor branch`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-forget"></a>
### `UO.Forget`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Forget(name: Variant)
```

**Описание**

UO.Forget — command, зареєстрований поточним runtime InjectionScript. Параметри: name: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Forget"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 name: consumed by the Forget branch |

**Пример Yoko Script**

```vb
UO.Forget('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Forget"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 name: consumed by the Forget branch`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-foundedparamid"></a>
### `UO.FoundedParamId`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FoundedParamId() -> Variant
```

**Описание**

UO.FoundedParamId — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["FoundedParamId"]; BRIDGE CONTRACT -&gt; IApiBridge.JournalTextType.


**Пример Yoko Script**

```vb
VAR value = UO.FoundedParamId()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["FoundedParamId"]`
- `BRIDGE CONTRACT -> IApiBridge.JournalTextType`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalTextType(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTextType(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTextType(index: Int32)`
- `RESULT -> new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalTextType(foundedTextIndex) : 0)`
- `BRANCH LOGIC -> return new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalTextType(foundedTextIndex) : 0);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-frozen"></a>
### `UO.Frozen`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Frozen() -> Integer
UO.Frozen(value: Variant) -> Integer
UO.Frozen -> Integer
```

**Описание**

Frozen — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.Frozen(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-funrunning"></a>
### `UO.FunRunning`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.FunRunning(subrutineName: String) -> Integer
```

**Описание**

UO.FunRunning — function, зареєстрований поточним runtime InjectionScript. Параметри: subrutineName: String. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.FunRunning; ARGUMENT CONTRACT -&gt; position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.FunRunning(subrutineName: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `subrutineName` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.FunRunning('savedObject')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.FunRunning`
- `ARGUMENT CONTRACT -> position 1 subrutineName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.FunRunning(subrutineName: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.FunRunning(subrutineName: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FunRunning(subrutineName: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FunRunning(subrutineName: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-gameserveripstring"></a>
### `UO.GameServerIPString`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GameServerIPString() -> Variant
```

**Описание**

UO.GameServerIPString — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GameServerIPString"]; BRIDGE CONTRACT -&gt; IApiBridge.GameServerAddress.


**Пример Yoko Script**

```vb
VAR value = UO.GameServerIPString()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GameServerIPString"]`
- `BRIDGE CONTRACT -> IApiBridge.GameServerAddress`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GameServerAddress: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_GameServerAddress()`
- `RESULT -> new InjectionValue(bridge.GameServerAddress)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GameServerAddress);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-gate"></a>
### `UO.Gate`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Gate()
UO.Gate(target: Variant)
```

**Описание**

UO.Gate — command, зареєстрований поточним runtime InjectionScript. Параметри: target: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Gate"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `target` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 target: consumed by the Gate branch |

**Пример Yoko Script**

```vb
UO.Gate(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Gate"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 target: consumed by the Gate branch`

</details>

---

<a id="api-uo-getaltname"></a>
### `UO.GetAltName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetAltName(ObjID: Variant) -> Variant
```

**Описание**

GetAltName — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetAltName"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetAltName(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetAltName"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetAltName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetAltName(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName(id: Int32)`
- `RESULT -> new InjectionValue(bridge.GetAltName(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetAltName(Arg(0)));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getautobuydelay"></a>
### `UO.GetAutoBuyDelay`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetAutoBuyDelay() -> Variant
```

**Описание**

GetAutoBuyDelay — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetAutoBuyDelay"]; STATE -&gt; InjectionApiState.AutoBuyDelay.


**Пример Yoko Script**

```vb
VAR value = UO.GetAutoBuyDelay()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetAutoBuyDelay"]`
- `STATE -> InjectionApiState.AutoBuyDelay`
- `BRIDGE CONTRACT -> IApiBridge.GetAutoBuyDelay`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetAutoBuyDelay()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay()`
- `RESULT -> new InjectionValue(value == 0 && state.AutoBuyDelay != 0 ? state.AutoBuyDelay : value)`
- `BRANCH LOGIC -> { int value = bridge.GetAutoBuyDelay(); return new InjectionValue(value == 0 && state.AutoBuyDelay != 0 ? state.AutoBuyDelay : value); }`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getautoselldelay"></a>
### `UO.GetAutoSellDelay`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetAutoSellDelay() -> Variant
```

**Описание**

GetAutoSellDelay — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetAutoSellDelay"]; STATE -&gt; InjectionApiState.AutoSellDelay.


**Пример Yoko Script**

```vb
VAR value = UO.GetAutoSellDelay()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetAutoSellDelay"]`
- `STATE -> InjectionApiState.AutoSellDelay`
- `BRIDGE CONTRACT -> IApiBridge.GetAutoSellDelay`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetAutoSellDelay()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay()`
- `RESULT -> new InjectionValue(value == 0 && state.AutoSellDelay != 0 ? state.AutoSellDelay : value)`
- `BRANCH LOGIC -> { int value = bridge.GetAutoSellDelay(); return new InjectionValue(value == 0 && state.AutoSellDelay != 0 ? state.AutoSellDelay : value); }`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getbuffbarinfo"></a>
### `UO.GetBuffBarInfo`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetBuffBarInfo() -> Variant
```

**Описание**

GetBuffBarInfo — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetBuffBarInfo"]; BRIDGE CONTRACT -&gt; IApiBridge.GetBuffBarInfo.


**Пример Yoko Script**

```vb
VAR value = UO.GetBuffBarInfo()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetBuffBarInfo"]`
- `BRIDGE CONTRACT -> IApiBridge.GetBuffBarInfo`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetBuffBarInfo()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo()`
- `CALL -> InjectionApiUO.StringArray`
- `RESULT -> StringArray(bridge.GetBuffBarInfo())`
- `BRANCH LOGIC -> return StringArray(bridge.GetBuffBarInfo());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getcliloc"></a>
### `UO.GetCliloc`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetCliloc(ObjID: Variant) -> Variant
```

**Описание**

GetCliloc — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetCliloc"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetCliloc(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetCliloc"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTooltip`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTooltip(objectId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip(objectId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip(objectId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTooltip(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTooltip(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getclilocbyid"></a>
### `UO.GetClilocByID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetClilocByID(ClilocID: Variant, Params: Variant) -> Variant
```

**Описание**

GetClilocByID — function, зареєстрований поточним runtime InjectionScript. Параметри: ClilocID: Variant, Params: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetClilocByID"]; ARGUMENT -&gt; position 1 ClilocID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ClilocID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ClilocID; read by Arg |
| `Params` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Params; read by StringArrayArg |

**Пример Yoko Script**

```vb
VAR value = UO.GetClilocByID(self, 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetClilocByID"]`
- `ARGUMENT -> position 1 ClilocID; read by Arg`
- `ARGUMENT -> position 2 Params; read by StringArrayArg`
- `BRIDGE CONTRACT -> IApiBridge.GetClilocById`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetClilocById(clilocId: Int32, parameters: String[])`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById(clilocId: Int32, parameters: String[])`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById(clilocId: Int32, parameters: String[])`
- `RESULT -> new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getcolor"></a>
### `UO.GetColor`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetColor(id: Variant) -> String
```

**Описание**

GetColor — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetColor(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetColor(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetColor`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetColor(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetColor(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getcontent"></a>
### `UO.GetContent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetContent(ID: Variant) -> Variant
```

**Описание**

GetContent — function, зареєстрований поточним runtime InjectionScript. Параметри: ID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetContent"]; ARGUMENT -&gt; position 1 ID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ID; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.GetContent(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetContent"]`
- `ARGUMENT -> position 1 ID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetContent`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetContent(containerId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent(containerId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent(containerId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetContent(Arg(0)).Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetContent(Arg(0)).Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getdex"></a>
### `UO.GetDex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetDex() -> Integer
UO.GetDex(ObjID: Variant) -> Variant
UO.GetDex -> Integer
```

**Описание**

GetDex — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetDex"]; IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetDex(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__12`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__12`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetDex"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.Dexterity`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Dexterity: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Dexterity()`
- `RESULT -> new InjectionValue(bridge.Dexterity)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Dexterity);`

</details>

---

<a id="api-uo-getdir"></a>
### `UO.GetDir`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetDir() -> Integer
UO.GetDir(id: Integer) -> Integer
UO.GetDir(id: String) -> Integer
UO.GetDir -> Integer
```

**Описание**

GetDir — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetDir(id: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetDir(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetDir`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDir()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetDir(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__30`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDir(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetDir(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-uo-geteasyuo"></a>
### `UO.GetEasyUO`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetEasyUO(number: Variant) -> String
```

**Описание**

GetEasyUO — function, зареєстрований поточним runtime InjectionScript. Параметри: number: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 number; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetEasyUO(number: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `number` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 number; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.GetEasyUO(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetEasyUO`
- `ARGUMENT CONTRACT -> position 1 number; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetEasyUO(number: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetEasyUO(number: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO(number: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO(number: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getflags"></a>
### `UO.GetFlags`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFlags(id: Variant) -> Integer
```

**Описание**

GetFlags — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetFlags(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.GetFlags(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetFlags`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetFlags(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetFlags(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getflying"></a>
### `UO.GetFlying`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFlying() -> Integer
UO.GetFlying(value: Variant) -> Integer
UO.GetFlying -> Integer
```

**Описание**

GetFlying — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetFlying(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-getfrozen"></a>
### `UO.GetFrozen`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetFrozen() -> Integer
UO.GetFrozen(value: Variant) -> Integer
UO.GetFrozen -> Integer
```

**Описание**

GetFrozen — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetFrozen(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-getgraphic"></a>
### `UO.GetGraphic`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetGraphic(id: Integer) -> String
UO.GetGraphic(id: String) -> String
```

**Описание**

GetGraphic — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Integer. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Integer` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetGraphic(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetGraphics`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetGraphics`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-uo-getinfo"></a>
### `UO.GetInfo`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetInfo(arg: String) -> String
```

**Описание**

GetInfo — function, зареєстрований поточним runtime InjectionScript. Параметри: arg: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 arg; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetInfo(arg: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `arg` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 arg; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetInfo('value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetInfo`
- `ARGUMENT CONTRACT -> position 1 arg; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetInfo(arg: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getint"></a>
### `UO.GetInt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetInt() -> Integer
UO.GetInt(ObjID: Variant) -> Variant
UO.GetInt -> Integer
```

**Описание**

GetInt — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetInt"]; IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetInt(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__11`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__11`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetInt"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.Intelligence`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Intelligence: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Intelligence()`
- `RESULT -> new InjectionValue(bridge.Intelligence)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Intelligence);`

</details>

---

<a id="api-uo-getlocked"></a>
### `UO.GetLocked`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetLocked(id: Variant) -> Integer
```

**Описание**

GetLocked — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetLocked(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.GetLocked(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetLocked`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetLocked(id: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLocked(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getmapcell"></a>
### `UO.GetMapCell`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMapCell(X: Variant, Y: Variant, WorldNum: Variant) -> Variant
```

**Описание**

GetMapCell — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant, WorldNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMapCell"]; ARGUMENT -&gt; position 1 X; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 WorldNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetMapCell(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMapCell"]`
- `ARGUMENT -> position 1 X; read by Arg`
- `ARGUMENT -> position 2 Y; read by Arg`
- `ARGUMENT -> position 3 WorldNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetLandscapeTile`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile(x: Int32, y: Int32, map: Int32)`
- `RESULT -> new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2)) .Select(value => new InjectionValue(value)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2)) .Select(value => new InjectionValue(value)).ToArray());`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-getmobile"></a>
### `UO.GetMobile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMobile(ID: Variant) -> Variant
```

**Описание**

GetMobile — function, зареєстрований поточним runtime InjectionScript. Параметри: ID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMobile"]; ARGUMENT -&gt; position 1 ID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ID; read by Arg |

**Пример Yoko Script**

```vb
VAR serial = UO.GetMobile(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMobile"]`
- `ARGUMENT -> position 1 ID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetDir`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetDir(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetHP`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetMaxHP`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMaxHP(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetName(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetNotoriety`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetNotoriety(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetX`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetX(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetY`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetY(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.GetZ`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetZ(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `RESULT -> new InjectionValue(new[] { new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)), new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)), new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id)) })`
- `BRANCH LOGIC -> { int id = Arg(0); return new InjectionValue(new[] { new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)), new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)), new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id)) }); }`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getmobiles"></a>
### `UO.GetMobiles`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetMobiles() -> Variant
```

**Описание**

GetMobiles — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetMobiles"]; BRIDGE CONTRACT -&gt; IApiBridge.GetMobiles.


**Пример Yoko Script**

```vb
VAR value = UO.GetMobiles()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetMobiles"]`
- `BRIDGE CONTRACT -> IApiBridge.GetMobiles`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetMobiles()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles()`
- `RESULT -> new InjectionValue(bridge.GetMobiles().Select(serial => new InjectionValue(serial)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetMobiles().Select(serial => new InjectionValue(serial)).ToArray());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getname"></a>
### `UO.GetName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: String | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetName() -> String
UO.GetName(id: Integer) -> String
UO.GetName(id: String) -> String
UO.GetName(ObjID: Variant) -> Variant
UO.GetName -> String
```

**Описание**

GetName — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetName"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR text = UO.GetName(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetName`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetName()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetName(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__39`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetName(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetName(id: Int32)`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetName"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetName`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetName(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-getparalisa"></a>
### `UO.GetParalisa`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetParalisa() -> Integer
UO.GetParalisa(value: Variant) -> Integer
UO.GetParalisa -> Integer
```

**Описание**

GetParalisa — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetParalisa(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-getparalysed"></a>
### `UO.GetParalysed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetParalysed() -> Integer
UO.GetParalysed(value: Variant) -> Integer
UO.GetParalysed -> Integer
```

**Описание**

GetParalysed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetParalysed(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-getparalyzed"></a>
### `UO.GetParalyzed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetParalyzed() -> Integer
UO.GetParalyzed(value: Variant) -> Integer
UO.GetParalyzed -> Integer
```

**Описание**

GetParalyzed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetParalyzed(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-getparent"></a>
### `UO.GetParent`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetParent(ObjID: Variant) -> Variant
```

**Описание**

GetParent — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetParent"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetParent(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetParent"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.ContainerOf`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ContainerOf(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf(id: Int32)`
- `RESULT -> new InjectionValue(bridge.ContainerOf(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.ContainerOf(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getprice"></a>
### `UO.GetPrice`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetPrice(ObjID: Variant) -> Variant
```

**Описание**

GetPrice — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetPrice"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetPrice(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetPrice"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetPrice`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetPrice(objectId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice(objectId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice(objectId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetPrice(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetPrice(Arg(0)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getquantity"></a>
### `UO.GetQuantity`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetQuantity(id: Integer) -> Integer
UO.GetQuantity(id: String) -> Integer
UO.GetQuantity(ObjID: Variant) -> Variant
```

**Описание**

GetQuantity — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetQuantity"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetQuantity(self)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetQuantity`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetQuantity(id: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetQuantity(id: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetQuantity(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity(id: Int32)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Integer`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetQuantity"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetQuantity`
- `RESULT -> new InjectionValue(bridge.GetQuantity(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetQuantity(Arg(0)));`

</details>

---

<a id="api-uo-getquestarrow"></a>
### `UO.GetQuestArrow`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetQuestArrow(point: Variant) -> Variant
```

**Описание**

GetQuestArrow — function, зареєстрований поточним runtime InjectionScript. Параметри: point: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetQuestArrow"]; IGNORED ARGUMENT -&gt; position 1 point; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `point` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | IGNORED ARGUMENT -&gt; position 1 point; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetQuestArrow(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetQuestArrow"]`
- `IGNORED ARGUMENT -> position 1 point; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.GetQuestArrow`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetQuestArrow()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow()`
- `RESULT -> new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getresist"></a>
### `UO.GetResist`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetResist(resistance: Variant) -> Integer
```

**Описание**

GetResist — function, зареєстрований поточним runtime InjectionScript. Параметри: resistance: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.GetResistance; ARGUMENT CONTRACT -&gt; position 1 resistance; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetResistance.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `resistance` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 resistance; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.GetResist(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetResistance`
- `ARGUMENT CONTRACT -> position 1 resistance; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetResistance`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-getrun"></a>
### `UO.GetRun`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetRun() -> Integer
UO.GetRun(id: Variant) -> Integer
```

**Описание**

GetRun — function, зареєстрований поточним runtime InjectionScript. Параметри: id: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetRun(id: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `id` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT CONTRACT -&gt; position 1 id; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR serial = UO.GetRun(self)
IF serial <> 0 THEN
    UO.Print('Object found: ' + CStr(serial))
ELSE
    UO.Print('Object not found')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetRun`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetRun()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetRun(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun(id: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 id; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetRun(id: InjectionValue)`

</details>

---

<a id="api-uo-getstatlockstate"></a>
### `UO.GetStatLockState`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStatLockState(statNum: Variant) -> Variant
```

**Описание**

GetStatLockState — function, зареєстрований поточним runtime InjectionScript. Параметри: statNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStatLockState"]; ARGUMENT -&gt; position 1 statNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `statNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 statNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetStatLockState(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStatLockState"]`
- `ARGUMENT -> position 1 statNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetStatLockState`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetStatLockState(stat: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState(stat: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState(stat: Int32)`
- `RESULT -> new InjectionValue(bridge.GetStatLockState(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetStatLockState(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-getstr"></a>
### `UO.GetStr`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetStr() -> Integer
UO.GetStr(ObjID: Variant) -> Variant
UO.GetStr -> Integer
```

**Описание**

GetStr — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetStr"]; IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | IGNORED ARGUMENT -&gt; position 1 ObjID; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.GetStr(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__10`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_0.<RegisterCharacterGetterAliases>b__10`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetStr"]`
- `IGNORED ARGUMENT -> position 1 ObjID; accepted by this overload but not consumed by its current runtime branch`
- `BRIDGE CONTRACT -> IApiBridge.Strength`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Strength: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Strength()`
- `RESULT -> new InjectionValue(bridge.Strength)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Strength);`

</details>

---

<a id="api-uo-getsurfacez"></a>
### `UO.GetSurfaceZ`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetSurfaceZ(X: Variant, Y: Variant, WorldNum: Variant) -> Variant
```

**Описание**

GetSurfaceZ — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant, WorldNum: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetSurfaceZ"]; ARGUMENT -&gt; position 1 X; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by Arg |
| `WorldNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 3 WorldNum; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetSurfaceZ(UO.GetX(self), UO.GetY(self), 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetSurfaceZ"]`
- `ARGUMENT -> position 1 X; read by Arg`
- `ARGUMENT -> position 2 Y; read by Arg`
- `ARGUMENT -> position 3 WorldNum; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetSurfaceZ`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetSurfaceZ(x: Int32, y: Int32, map: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ(x: Int32, y: Int32, map: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ(x: Int32, y: Int32, map: Int32)`
- `RESULT -> new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`

</details>

---

<a id="api-uo-gettitle"></a>
### `UO.GetTitle`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetTitle(ObjID: Variant) -> Variant
```

**Описание**

GetTitle — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTitle"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTitle(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTitle"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTitle`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTitle(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-gettooltip"></a>
### `UO.GetTooltip`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetTooltip(ObjID: Variant) -> Variant
```

**Описание**

GetTooltip — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTooltip"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTooltip(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTooltip"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTooltip`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTooltip(objectId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip(objectId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip(objectId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTooltip(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTooltip(Arg(0)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-gettooltiprec"></a>
### `UO.GetTooltipRec`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetTooltipRec(ObjID: Variant) -> Variant
```

**Описание**

GetTooltipRec — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["GetTooltipRec"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.GetTooltipRec(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["GetTooltipRec"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetTooltipClilocs`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetTooltipClilocs(objectId: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipClilocs(objectId: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipClilocs(objectId: Int32)`
- `RESULT -> new InjectionValue(bridge.GetTooltipClilocs(Arg(0)).Select(cliloc => new InjectionValue(cliloc)).ToArray())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetTooltipClilocs(Arg(0)).Select(cliloc => new InjectionValue(cliloc)).ToArray());`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-getusercodepage"></a>
### `UO.GetUserCodepage`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetUserCodepage() -> Integer
```

**Описание**

GetUserCodepage — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.NativeSubrutineDefinition.Call; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.GetUserCodepage(); DATA -&gt; script arguments -&gt; ClassicUO GameActions/client state -&gt; server packet or local client action.


**Пример Yoko Script**

```vb
VAR value = UO.GetUserCodepage()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.GetUserCodepage`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.GetUserCodepage()`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-getword"></a>
### `UO.GetWord`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.GetWord(value: String, wordIndex: Integer) -> String
UO.GetWord(value: String, wordIndex: Integer, delimiter: String) -> String
```

**Описание**

GetWord — function, зареєстрований поточним runtime InjectionScript. Параметри: value: String, wordIndex: Integer, delimiter: String. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi.GetWord; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 wordIndex; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as String |
| `wordIndex` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 2 wordIndex; consumed by the registered native delegate in its declared positional order as Integer |
| `delimiter` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 3 delimiter; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.GetWord('value', 1, 'value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApi.GetWord`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 wordIndex; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.GetWord(value: String, wordIndex: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 3 delimiter; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApi.GetWord(value: String, wordIndex: Int32, delimiter: String)`

</details>

---

<a id="api-uo-ground"></a>
### `UO.Ground`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Ground() -> Variant
```

**Описание**

UO.Ground — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Ground"]; RESULT -&gt; new InjectionValue(0).


**Пример Yoko Script**

```vb
VAR value = UO.Ground()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Ground"]`
- `RESULT -> new InjectionValue(0)`
- `BRANCH LOGIC -> return new InjectionValue(0);`
- `DATA -> built-in Yoko constant registered by InjectionApiUO; the value is supplied directly by the interpreter`

</details>

---

<a id="api-uo-help"></a>
### `UO.Help`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Help()
```

**Описание**

UO.Help — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Help"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.Help()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Help"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-helprequest"></a>
### `UO.HelpRequest`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.HelpRequest() -> Variant
```

**Описание**

UO.HelpRequest — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["HelpRequest"]; BRIDGE CONTRACT -&gt; IApiBridge.HelpRequest.


**Пример Yoko Script**

```vb
VAR value = UO.HelpRequest()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["HelpRequest"]`
- `BRIDGE CONTRACT -> IApiBridge.HelpRequest`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.HelpRequest()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.HelpRequest(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-hex2int"></a>
### `UO.Hex2Int`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Hex2Int(value: Variant) -> Integer
```

**Описание**

UO.Hex2Int — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Hex2Int; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Hex2Int(value: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.Hex2Int(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Hex2Int`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Hex2Int(value: InjectionValue)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-http-body"></a>
### `UO.HTTP_Body`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.HTTP_Body() -> Variant
```

**Описание**

UO.HTTP_Body — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["HTTP_Body"]; STATE -&gt; InjectionApiState.HttpBody.


**Пример Yoko Script**

```vb
VAR value = UO.HTTP_Body()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["HTTP_Body"]`
- `STATE -> InjectionApiState.HttpBody`
- `RESULT -> new InjectionValue(state.HttpBody)`
- `BRANCH LOGIC -> return new InjectionValue(state.HttpBody);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-http-get"></a>
### `UO.HTTP_Get`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.HTTP_Get(URL: Variant) -> Variant
UO.HTTP_Get(URL: Variant, LStream: Variant) -> Variant
```

**Описание**

UO.HTTP_Get — function, зареєстрований поточним runtime InjectionScript. Параметри: URL: Variant, LStream: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["HTTP_Get"]; ARGUMENT -&gt; position 1 URL; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `URL` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 URL; read by Text |
| `LStream` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | IGNORED ARGUMENT -&gt; position 2 LStream; accepted by this overload but not consumed by its current runtime branch |

**Пример Yoko Script**

```vb
VAR value = UO.HTTP_Get('https://example.invalid', 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["HTTP_Get"]`
- `ARGUMENT -> position 1 URL; read by Text`
- `STATE -> InjectionApiState.HttpBody`
- `STATE -> InjectionApiState.HttpHeader`
- `BRIDGE CONTRACT -> IApiBridge.HttpRequest`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.HttpRequest(method: String, url: String, body: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest(method: String, url: String, body: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest(method: String, url: String, body: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> { string[] response = bridge.HttpRequest("GET", Text(0), string.Empty); state.HttpBody = response.Length > 0 ? response[0] : string.Empty; state.HttpHeader = response.Length > 1 ? response[1] : string.Empty; return InjectionValue.Unit; }`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `IGNORED ARGUMENT -> position 2 LStream; accepted by this overload but not consumed by its current runtime branch`

</details>

---

<a id="api-uo-http-header"></a>
### `UO.HTTP_Header`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.HTTP_Header() -> Variant
```

**Описание**

UO.HTTP_Header — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["HTTP_Header"]; STATE -&gt; InjectionApiState.HttpHeader.


**Пример Yoko Script**

```vb
VAR value = UO.HTTP_Header()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["HTTP_Header"]`
- `STATE -> InjectionApiState.HttpHeader`
- `RESULT -> new InjectionValue(state.HttpHeader)`
- `BRANCH LOGIC -> return new InjectionValue(state.HttpHeader);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-http-post"></a>
### `UO.HTTP_Post`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.HTTP_Post(URL: Variant, PostData: Variant) -> Variant
```

**Описание**

UO.HTTP_Post — function, зареєстрований поточним runtime InjectionScript. Параметри: URL: Variant, PostData: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["HTTP_Post"]; ARGUMENT -&gt; position 1 URL; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `URL` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 URL; read by Text |
| `PostData` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 PostData; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.HTTP_Post('https://example.invalid', 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["HTTP_Post"]`
- `ARGUMENT -> position 1 URL; read by Text`
- `ARGUMENT -> position 2 PostData; read by Text`
- `STATE -> InjectionApiState.HttpBody`
- `STATE -> InjectionApiState.HttpHeader`
- `BRIDGE CONTRACT -> IApiBridge.HttpRequest`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.HttpRequest(method: String, url: String, body: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest(method: String, url: String, body: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest(method: String, url: String, body: String)`
- `RESULT -> new InjectionValue(state.HttpBody)`
- `BRANCH LOGIC -> { string[] response = bridge.HttpRequest("POST", Text(0), Text(1)); state.HttpBody = response.Length > 0 ? response[0] : string.Empty; state.HttpHeader = response.Length > 1 ? response[1] : string.Empty; return new InjectionValue(state.HttpBody); }`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-info"></a>
### `UO.Info`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Info()
UO.Info(object: Variant)
```

**Описание**

UO.Info — command, зареєстрований поточним runtime InjectionScript. Параметри: object: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Info"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `object` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 object: consumed by the Info branch |

**Пример Yoko Script**

```vb
UO.Info(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Info"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 object: consumed by the Info branch`

</details>

---

<a id="api-uo-infocolor"></a>
### `UO.InfoColor`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.InfoColor()
UO.InfoColor(object: Variant)
```

**Описание**

UO.InfoColor — command, зареєстрований поточним runtime InjectionScript. Параметри: object: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["InfoColor"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `object` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 object: consumed by the InfoColor branch |

**Пример Yoko Script**

```vb
UO.InfoColor(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["InfoColor"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 object: consumed by the InfoColor branch`

</details>

---

<a id="api-uo-inj2euo"></a>
### `UO.Inj2EUO`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Inj2EUO(serialValue: Variant) -> String
```

**Описание**

UO.Inj2EUO — function, зареєстрований поточним runtime InjectionScript. Параметри: serialValue: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Inj2EUO; ARGUMENT CONTRACT -&gt; position 1 serialValue; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Inj2EUO(serialValue: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `serialValue` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 serialValue; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.Inj2EUO(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Inj2EUO`
- `ARGUMENT CONTRACT -> position 1 serialValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Inj2EUO(serialValue: InjectionValue)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-inparty"></a>
### `UO.InParty`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.InParty() -> Variant
```

**Описание**

UO.InParty — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["InParty"]; BRIDGE CONTRACT -&gt; IApiBridge.InParty.


**Пример Yoko Script**

```vb
VAR value = UO.InParty()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["InParty"]`
- `BRIDGE CONTRACT -> IApiBridge.InParty`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.InParty()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty()`
- `RESULT -> new InjectionValue(bridge.InParty())`
- `BRANCH LOGIC -> return new InjectionValue(bridge.InParty());`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-int"></a>
### `UO.Int`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Int() -> Variant
UO.Int -> Integer
```

**Описание**

Int — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApi+&lt;&gt;c.&lt;Register&gt;b__8_8; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Intelligence: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Int
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Int"]`
- `BRIDGE CONTRACT -> IApiBridge.Intelligence`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Intelligence: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Intelligence()`
- `RESULT -> new InjectionValue(bridge.Intelligence)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Intelligence);`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Int()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Int`

</details>

---

<a id="api-uo-int2hex"></a>
### `UO.Int2Hex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `String`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Int2Hex(value: Variant) -> String
```

**Описание**

UO.Int2Hex — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Int2Hex; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Int2Hex(value: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR text = UO.Int2Hex(1)
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Int2Hex`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Int2Hex(value: InjectionValue)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-invitetoparty"></a>
### `UO.InviteToParty`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.InviteToParty(ObjID: Variant) -> Variant
```

**Описание**

UO.InviteToParty — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["InviteToParty"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.InviteToParty(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["InviteToParty"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.PartyInvite`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PartyInvite(serial: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite(serial: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite(serial: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.PartyInvite(Arg(0)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-isfemale"></a>
### `UO.IsFemale`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsFemale(ObjID: Variant) -> Variant
```

**Описание**

UO.IsFemale — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsFemale"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsFemale(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsFemale"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.IsFemale`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsFemale(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsFemale(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsFemale(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-isflying"></a>
### `UO.IsFlying`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsFlying() -> Integer
UO.IsFlying(value: Variant) -> Integer
UO.IsFlying -> Integer
```

**Описание**

IsFlying — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsFlying(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-isfrozen"></a>
### `UO.IsFrozen`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsFrozen() -> Integer
UO.IsFrozen(value: Variant) -> Integer
UO.IsFrozen -> Integer
```

**Описание**

IsFrozen — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsFrozen(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-ishouse"></a>
### `UO.IsHouse`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsHouse(ObjID: Variant) -> Variant
```

**Описание**

UO.IsHouse — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsHouse"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsHouse(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsHouse"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.IsHouse`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsHouse(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse(id: Int32)`
- `RESULT -> new InjectionValue(bridge.IsHouse(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.IsHouse(Arg(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-ismovable"></a>
### `UO.IsMovable`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsMovable(ObjID: Variant) -> Variant
```

**Описание**

UO.IsMovable — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsMovable"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsMovable(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsMovable"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.IsMovable`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.IsMovable(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable(id: Int32)`
- `RESULT -> new InjectionValue(bridge.IsMovable(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.IsMovable(Arg(0)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-isparalysed"></a>
### `UO.IsParalysed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsParalysed() -> Integer
UO.IsParalysed(value: Variant) -> Integer
UO.IsParalysed -> Integer
```

**Описание**

IsParalysed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.IsParalysed(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-isparalyzed"></a>
### `UO.IsParalyzed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID: Variant) -> Variant
UO.IsParalyzed -> Integer
```

**Описание**

IsParalyzed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | нет | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsParalyzed(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsParalyzed"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetLocked`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLocked(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));`

</details>

---

<a id="api-uo-isrunning"></a>
### `UO.IsRunning`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsRunning(ObjID: Variant) -> Variant
```

**Описание**

UO.IsRunning — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsRunning"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsRunning(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsRunning"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetRun`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetRun(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-isyellowhits"></a>
### `UO.IsYellowHits`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.IsYellowHits(ObjID: Variant) -> Variant
```

**Описание**

UO.IsYellowHits — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["IsYellowHits"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR success = UO.IsYellowHits(self)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["IsYellowHits"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.GetYellowBar`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetYellowBar(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-keypress"></a>
### `UO.KeyPress`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.KeyPress(key: Integer)
UO.KeyPress(key: Integer, count: Integer)
UO.KeyPress(key: Integer, count: Integer, delay: Integer)
```

**Описание**

UO.KeyPress — command, зареєстрований поточним runtime InjectionScript. Параметри: key: Integer, count: Integer, delay: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.KeyPress; ARGUMENT CONTRACT -&gt; position 1 key; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 count; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `key` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 key; consumed by the registered native delegate in its declared positional order as Integer |
| `count` | `Integer` | нет | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT CONTRACT -&gt; position 2 count; consumed by the registered native delegate in its declared positional order as Integer |
| `delay` | `Integer` | нет | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT CONTRACT -&gt; position 3 delay; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.KeyPress(1, 1, 3000)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.KeyPress`
- `ARGUMENT CONTRACT -> position 1 key; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.KeyPress(key: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.KeyPress(key: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress(key: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress(key: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 2 count; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.KeyPress(key: Int32, count: Int32)`
- `ARGUMENT CONTRACT -> position 3 delay; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.KeyPress(key: Int32, count: Int32, delay: Int32)`

</details>

---

<a id="api-uo-launch"></a>
### `UO.Launch`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Launch(fileName: String)
```

**Описание**

UO.Launch — command, зареєстрований поточним runtime InjectionScript. Параметри: fileName: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Launch; ARGUMENT CONTRACT -&gt; position 1 fileName; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Launch(fileName: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `fileName` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 fileName; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.Launch('script.sc')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Launch`
- `ARGUMENT CONTRACT -> position 1 fileName; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Launch(fileName: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-light"></a>
### `UO.Light`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Light()
UO.Light(value: Variant)
```

**Описание**

UO.Light — command, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Light"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 value: consumed by the Light branch |

**Пример Yoko Script**

```vb
UO.Light(1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Light"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 value: consumed by the Light branch`

</details>

---

<a id="api-uo-lineid"></a>
### `UO.LineID`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LineID() -> Variant
```

**Описание**

UO.LineID — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LineID"]; BRIDGE CONTRACT -&gt; IApiBridge.JournalSerialInt.


**Пример Yoko Script**

```vb
VAR value = UO.LineID()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LineID"]`
- `BRIDGE CONTRACT -> IApiBridge.JournalSerialInt`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalSerialInt(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerialInt(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerialInt(index: Int32)`
- `RESULT -> new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalSerialInt(foundedTextIndex) : 0)`
- `BRANCH LOGIC -> return new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalSerialInt(foundedTextIndex) : 0);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-lineindex"></a>
### `UO.LineIndex`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LineIndex() -> Variant
```

**Описание**

UO.LineIndex — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LineIndex"]; RESULT -&gt; new InjectionValue(foundedTextIndex).


**Пример Yoko Script**

```vb
VAR value = UO.LineIndex()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LineIndex"]`
- `RESULT -> new InjectionValue(foundedTextIndex)`
- `BRANCH LOGIC -> return new InjectionValue(foundedTextIndex);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-linename"></a>
### `UO.LineName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LineName() -> Variant
```

**Описание**

UO.LineName — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LineName"]; BRIDGE CONTRACT -&gt; IApiBridge.JournalName.


**Пример Yoko Script**

```vb
VAR value = UO.LineName()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LineName"]`
- `BRIDGE CONTRACT -> IApiBridge.JournalName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.JournalName(index: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalName(index: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalName(index: Int32)`
- `RESULT -> new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalName(foundedTextIndex) : string.Empty)`
- `BRANCH LOGIC -> return new InjectionValue(foundedTextIndex >= 0 ? bridge.JournalName(foundedTextIndex) : string.Empty);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-losoptions"></a>
### `UO.LOSOptions`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.LOSOptions() -> Variant
UO.LOSOptions(value: Variant) -> Variant
```

**Описание**

UO.LOSOptions — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["LOSOptions"]; ARGUMENT -&gt; position 1 value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 arg1; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.LOSOptions(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["LOSOptions"]`
- `ARGUMENT -> position 1 arg1; read by Arg`
- `STATE -> InjectionApiState.LosOptions`
- `RESULT -> new InjectionValue(state.LosOptions)`
- `BRANCH LOGIC -> if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);`
- `DATA -> ClassicUO loaded map, land, static and dynamic world-tile data`
- `ARGUMENT -> position 1 value; read by Arg`

</details>

---

<a id="api-uo-mfgi"></a>
### `UO.MFGI`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MFGI()
```

**Описание**

UO.MFGI — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["MFGI"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.MFGI()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["MFGI"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-mobilecanberenamed"></a>
### `UO.MobileCanBeRenamed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.MobileCanBeRenamed(MobID: Variant) -> Variant
```

**Описание**

UO.MobileCanBeRenamed — function, зареєстрований поточним runtime InjectionScript. Параметри: MobID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["MobileCanBeRenamed"]; ARGUMENT -&gt; position 1 MobID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `MobID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 MobID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.MobileCanBeRenamed(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["MobileCanBeRenamed"]`
- `ARGUMENT -> position 1 MobID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.CanChangeName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.CanChangeName(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName(id: Int32)`
- `RESULT -> new InjectionValue(bridge.CanChangeName(Arg(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.CanChangeName(Arg(0)));`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-morph"></a>
### `UO.Morph`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Morph(type: Integer)
UO.Morph(type: String)
```

**Описание**

UO.Morph — command, зареєстрований поточним runtime InjectionScript. Параметри: type: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Morph; ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Morph(type: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Integer` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.Morph(0x0F43)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Morph`
- `ARGUMENT CONTRACT -> position 1 type; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Morph(type: String)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Morph(type: Int32)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Morph(type: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph(type: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph(type: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 type; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-uo-msg"></a>
### `UO.Msg`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Msg(message: String)
```

**Описание**

UO.Msg — command, зареєстрований поточним runtime InjectionScript. Параметри: message: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Msg; ARGUMENT CONTRACT -&gt; position 1 message; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Msg(message: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `message` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 message; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.Msg('Completed')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Msg`
- `ARGUMENT CONTRACT -> position 1 message; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Msg(message: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ServerPrint(message: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint(message: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint(message: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-opendoor"></a>
### `UO.OpenDoor`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.OpenDoor()
```

**Описание**

UO.OpenDoor — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["OpenDoor"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.OpenDoor()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["OpenDoor"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.OpenDoor()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-paralysed"></a>
### `UO.Paralysed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Paralysed() -> Integer
UO.Paralysed(value: Variant) -> Integer
UO.Paralysed -> Integer
```

**Описание**

Paralysed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.Paralysed(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-paralyzed"></a>
### `UO.Paralyzed`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Paralyzed() -> Variant
UO.Paralyzed(value: Variant) -> Integer
UO.Paralyzed -> Integer
```

**Описание**

Paralyzed — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass32_1.&lt;RegisterCharacterGetterAliases&gt;b__42.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `value` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR success = UO.Paralyzed(1)
IF success THEN
    UO.Print('Success')
ELSE
    UO.Print('Command returned FALSE')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Paralyzed"]`
- `BRIDGE CONTRACT -> IApiBridge.GetLocked`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetLocked(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetLocked(bridge.Self))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetLocked(bridge.Self));`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__41`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`
- `ARGUMENT CONTRACT -> position 1 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass32_1.<RegisterCharacterGetterAliases>b__42`

</details>

---

<a id="api-uo-partyacceptinvite"></a>
### `UO.PartyAcceptInvite`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PartyAcceptInvite() -> Variant
```

**Описание**

UO.PartyAcceptInvite — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PartyAcceptInvite"]; BRIDGE CONTRACT -&gt; IApiBridge.PartyAcceptInvite.


**Пример Yoko Script**

```vb
VAR value = UO.PartyAcceptInvite()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PartyAcceptInvite"]`
- `BRIDGE CONTRACT -> IApiBridge.PartyAcceptInvite`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PartyAcceptInvite()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.PartyAcceptInvite(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-partycanlootme"></a>
### `UO.PartyCanLootMe`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PartyCanLootMe(Value: Variant) -> Variant
```

**Описание**

UO.PartyCanLootMe — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PartyCanLootMe"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.PartyCanLootMe(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PartyCanLootMe"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.PartyCanLoot`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PartyCanLoot(enabled: Boolean)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot(enabled: Boolean)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot(enabled: Boolean)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.PartyCanLoot(Arg(0) != 0); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-partydeclineinvite"></a>
### `UO.PartyDeclineInvite`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PartyDeclineInvite() -> Variant
```

**Описание**

UO.PartyDeclineInvite — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PartyDeclineInvite"]; BRIDGE CONTRACT -&gt; IApiBridge.PartyDeclineInvite.


**Пример Yoko Script**

```vb
VAR value = UO.PartyDeclineInvite()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PartyDeclineInvite"]`
- `BRIDGE CONTRACT -> IApiBridge.PartyDeclineInvite`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PartyDeclineInvite()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.PartyDeclineInvite(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-partyleave"></a>
### `UO.PartyLeave`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PartyLeave() -> Variant
```

**Описание**

UO.PartyLeave — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PartyLeave"]; BRIDGE CONTRACT -&gt; IApiBridge.PartyLeave.


**Пример Yoko Script**

```vb
VAR value = UO.PartyLeave()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PartyLeave"]`
- `BRIDGE CONTRACT -> IApiBridge.PartyLeave`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PartyLeave()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.PartyLeave(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-picking"></a>
### `UO.Picking`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Picking() -> Integer
```

**Описание**

UO.Picking — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Picking; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Picking(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Picking().


**Пример Yoko Script**

```vb
VAR value = UO.Picking()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Picking`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Picking()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Picking()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-playwav"></a>
### `UO.PlayWav`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PlayWav(file: String) -> Integer
UO.PlayWav(FileName: Variant) -> Variant
```

**Описание**

UO.PlayWav — function, зареєстрований поточним runtime InjectionScript. Параметри: FileName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PlayWav"]; ARGUMENT -&gt; position 1 FileName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `FileName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 file; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = UO.PlayWav('script.sc')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.PlayWav`
- `ARGUMENT CONTRACT -> position 1 file; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.PlayWav(file: String)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.PlayWav(file: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav(file: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav(file: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PlayWav"]`
- `ARGUMENT -> position 1 FileName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.PlayWav`
- `RESULT -> new InjectionValue(bridge.PlayWav(Text(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.PlayWav(Text(0)));`

</details>

---

<a id="api-uo-predictedx"></a>
### `UO.PredictedX`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PredictedX() -> Variant
```

**Описание**

UO.PredictedX — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PredictedX"]; BRIDGE CONTRACT -&gt; IApiBridge.GetX.


**Пример Yoko Script**

```vb
VAR value = UO.PredictedX()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PredictedX"]`
- `BRIDGE CONTRACT -> IApiBridge.GetX`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetX(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetX(bridge.Self))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetX(bridge.Self));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-predictedy"></a>
### `UO.PredictedY`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PredictedY() -> Variant
```

**Описание**

UO.PredictedY — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PredictedY"]; BRIDGE CONTRACT -&gt; IApiBridge.GetY.


**Пример Yoko Script**

```vb
VAR value = UO.PredictedY()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PredictedY"]`
- `BRIDGE CONTRACT -> IApiBridge.GetY`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetY(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetY(bridge.Self))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetY(bridge.Self));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-predictedz"></a>
### `UO.PredictedZ`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.PredictedZ() -> Variant
```

**Описание**

UO.PredictedZ — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["PredictedZ"]; BRIDGE CONTRACT -&gt; IApiBridge.GetZ.


**Пример Yoko Script**

```vb
VAR value = UO.PredictedZ()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["PredictedZ"]`
- `BRIDGE CONTRACT -> IApiBridge.GetZ`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GetZ(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ(id: Int32)`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `RESULT -> new InjectionValue(bridge.GetZ(bridge.Self))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GetZ(bridge.Self));`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-press"></a>
### `UO.Press`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Press(key: Integer)
UO.Press(key: Integer, count: Integer)
UO.Press(key: Integer, count: Integer, delay: Integer)
```

**Описание**

UO.Press — command, зареєстрований поточним runtime InjectionScript. Параметри: key: Integer, count: Integer, delay: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Press; ARGUMENT CONTRACT -&gt; position 1 key; consumed by the registered native delegate in its declared positional order as Integer; ARGUMENT CONTRACT -&gt; position 2 count; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `key` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 key; consumed by the registered native delegate in its declared positional order as Integer |
| `count` | `Integer` | нет | — | non-negative integer; 0 has command-specific meaning documented in its description | ARGUMENT CONTRACT -&gt; position 2 count; consumed by the registered native delegate in its declared positional order as Integer |
| `delay` | `Integer` | нет | — | non-negative milliseconds; 3000 = 3 seconds | ARGUMENT CONTRACT -&gt; position 3 delay; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
UO.Press(1, 1, 3000)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Press`
- `ARGUMENT CONTRACT -> position 1 key; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Press(key: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 2 count; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Press(key: Int32, count: Int32)`
- `ARGUMENT CONTRACT -> position 3 delay; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Press(key: Int32, count: Int32, delay: Int32)`

</details>

---

<a id="api-uo-proxyip"></a>
### `UO.ProxyIP`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ProxyIP() -> Variant
```

**Описание**

UO.ProxyIP — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ProxyIP"]; BRIDGE CONTRACT -&gt; IApiBridge.GameServerAddress.


**Пример Yoko Script**

```vb
VAR value = UO.ProxyIP()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ProxyIP"]`
- `BRIDGE CONTRACT -> IApiBridge.GameServerAddress`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GameServerAddress: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_GameServerAddress()`
- `RESULT -> new InjectionValue(bridge.GameServerAddress)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GameServerAddress);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-proxyport"></a>
### `UO.ProxyPort`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ProxyPort() -> Variant
```

**Описание**

UO.ProxyPort — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ProxyPort"]; BRIDGE CONTRACT -&gt; IApiBridge.GameServerPort.


**Пример Yoko Script**

```vb
VAR value = UO.ProxyPort()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ProxyPort"]`
- `BRIDGE CONTRACT -> IApiBridge.GameServerPort`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.GameServerPort: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_GameServerPort()`
- `RESULT -> new InjectionValue(bridge.GameServerPort)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.GameServerPort);`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-questrequest"></a>
### `UO.QuestRequest`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.QuestRequest() -> Variant
```

**Описание**

UO.QuestRequest — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["QuestRequest"]; BRIDGE CONTRACT -&gt; IApiBridge.QuestRequest.


**Пример Yoko Script**

```vb
VAR value = UO.QuestRequest()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["QuestRequest"]`
- `BRIDGE CONTRACT -> IApiBridge.QuestRequest`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.QuestRequest()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.QuestRequest(); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-random"></a>
### `UO.Random`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Random(max: Integer) -> Integer
```

**Описание**

UO.Random — function, зареєстрований поточним runtime InjectionScript. Параметри: max: Integer. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Random; ARGUMENT CONTRACT -&gt; position 1 max; consumed by the registered native delegate in its declared positional order as Integer; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Random(max: Int32).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `max` | `Integer` | да | — | decimal integer or 0x-prefixed hexadecimal integer within the command-specific range | ARGUMENT CONTRACT -&gt; position 1 max; consumed by the registered native delegate in its declared positional order as Integer |

**Пример Yoko Script**

```vb
VAR value = UO.Random(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Random`
- `ARGUMENT CONTRACT -> position 1 max; consumed by the registered native delegate in its declared positional order as Integer`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Random(max: Int32)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-rename"></a>
### `UO.Rename`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Rename(mobile: Variant, newName: Variant)
```

**Описание**

UO.Rename — command, зареєстрований поточним runtime InjectionScript. Параметри: mobile: Variant, newName: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Rename"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `mobile` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 mobile: consumed by the Rename branch |
| `newName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 newName: consumed by the Rename branch |

**Пример Yoko Script**

```vb
UO.Rename(self, 'savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Rename"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 mobile: consumed by the Rename branch`
- `ARGUMENT -> position 2 newName: consumed by the Rename branch`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-renamemobile"></a>
### `UO.RenameMobile`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RenameMobile(MobID: Variant, NewName: Variant) -> Variant
```

**Описание**

UO.RenameMobile — function, зареєстрований поточним runtime InjectionScript. Параметри: MobID: Variant, NewName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["RenameMobile"]; ARGUMENT -&gt; position 1 MobID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `MobID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 MobID; read by Arg |
| `NewName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 NewName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.RenameMobile(self, 'savedObject')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["RenameMobile"]`
- `ARGUMENT -> position 1 MobID; read by Arg`
- `ARGUMENT -> position 2 NewName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.RenameMobile`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.RenameMobile(mobileId: Int32, name: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile(mobileId: Int32, name: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile(mobileId: Int32, name: String)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.RenameMobile(Arg(0), Text(1)); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Items / World.Mobiles / container and object collections`

</details>

---

<a id="api-uo-requeststats"></a>
### `UO.RequestStats`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.RequestStats(ObjID: Variant) -> Variant
```

**Описание**

UO.RequestStats — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["RequestStats"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.RequestStats(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["RequestStats"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.RequestStats`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.RequestStats(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats(id: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.RequestStats(Arg(0)); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-resend"></a>
### `UO.Resend`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Resend()
```

**Описание**

UO.Resend — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Resend"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.Resend()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Resend"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-salute"></a>
### `UO.Salute`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Salute() -> Variant
```

**Описание**

UO.Salute — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["Salute"]; BRIDGE CONTRACT -&gt; IApiBridge.Salute.


**Пример Yoko Script**

```vb
VAR value = UO.Salute()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Salute"]`
- `BRIDGE CONTRACT -> IApiBridge.Salute`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Salute()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.Salute(); return InjectionValue.Unit;`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-scanint"></a>
### `UO.ScanInt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ScanInt(textValue: Variant, startValue: Variant) -> Integer
```

**Описание**

UO.ScanInt — function, зареєстрований поточним runtime InjectionScript. Параметри: textValue: Variant, startValue: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.ScanInt; ARGUMENT CONTRACT -&gt; position 1 textValue; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 startValue; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `textValue` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 textValue; consumed by the registered native delegate in its declared positional order as Variant |
| `startValue` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 startValue; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.ScanInt('Completed', 1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.ScanInt`
- `ARGUMENT CONTRACT -> position 1 textValue; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 startValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.ScanInt(textValue: InjectionValue, startValue: InjectionValue)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-set"></a>
### `UO.Set`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Set(name: String, value: Integer)
UO.Set(name: String, valueStr: String)
```

**Описание**

UO.Set — command, зареєстрований поточним runtime InjectionScript. Параметри: name: String, value: Integer. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Set; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; ARGUMENT CONTRACT -&gt; position 2 value; consumed by the registered native delegate in its declared positional order as Integer.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |
| `valueStr` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 2 valueStr; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.Set('savedObject', 1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Set`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `ARGUMENT CONTRACT -> position 2 valueStr; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Set(name: String, value: Int32)`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Set(name: String, valueStr: String)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT CONTRACT -> position 2 value; consumed by the registered native delegate in its declared positional order as Integer`

</details>

---

<a id="api-uo-setarextparams"></a>
### `UO.SetARExtParams`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetARExtParams() -> Variant
UO.SetARExtParams(ShardName: Variant) -> Variant
UO.SetARExtParams(ShardName: Variant, CharName: Variant) -> Variant
UO.SetARExtParams(ShardName: Variant, CharName: Variant, UseAtEveryConnect: Variant) -> Variant
```

**Описание**

UO.SetARExtParams — function, зареєстрований поточним runtime InjectionScript. Параметри: ShardName: Variant, CharName: Variant, UseAtEveryConnect: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetARExtParams"]; ARGUMENT -&gt; position 1 ShardName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ShardName` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 arg1; read by Text |
| `CharName` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 arg2; read by Text |
| `UseAtEveryConnect` | `Variant` | нет | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 3 arg3; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetARExtParams('savedObject', 'savedObject', TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetARExtParams"]`
- `ARGUMENT -> position 1 arg1; read by Text`
- `ARGUMENT -> position 2 arg2; read by Text`
- `ARGUMENT -> position 3 arg3; read by Arg`
- `STATE -> InjectionApiState.AutoReconnectCharacter`
- `STATE -> InjectionApiState.AutoReconnectShard`
- `BRIDGE CONTRACT -> IApiBridge.SetAutoReconnect`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetAutoReconnect(enabled: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoReconnect(enabled: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoReconnect(enabled: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.AutoReconnectShard = arguments.Length > 0 ? Text(0) : string.Empty; state.AutoReconnectCharacter = arguments.Length > 1 ? Text(1) : string.Empty; if (arguments.Length > 2) bridge.SetAutoReconnect(Arg(2)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT -> position 1 ShardName; read by Text`
- `ARGUMENT -> position 2 CharName; read by Text`
- `ARGUMENT -> position 3 UseAtEveryConnect; read by Arg`

</details>

---

<a id="api-uo-setarm"></a>
### `UO.SetArm`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetArm(name: String)
```

**Описание**

UO.SetArm — command, зареєстрований поточним runtime InjectionScript. Параметри: name: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SetArm; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SetArm(name: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.SetArm('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SetArm`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetArm(name: String)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setautobuydelay"></a>
### `UO.SetAutoBuyDelay`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetAutoBuyDelay(Value: Variant) -> Variant
```

**Описание**

UO.SetAutoBuyDelay — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetAutoBuyDelay"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetAutoBuyDelay(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetAutoBuyDelay"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `STATE -> InjectionApiState.AutoBuyDelay`
- `BRIDGE CONTRACT -> IApiBridge.SetAutoBuyDelay`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetAutoBuyDelay(value: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyDelay(value: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyDelay(value: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.AutoBuyDelay = Math.Max(0, Arg(0)); bridge.SetAutoBuyDelay(state.AutoBuyDelay); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-setautoselldelay"></a>
### `UO.SetAutoSellDelay`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetAutoSellDelay(Value: Variant) -> Variant
```

**Описание**

UO.SetAutoSellDelay — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetAutoSellDelay"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetAutoSellDelay(1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetAutoSellDelay"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `STATE -> InjectionApiState.AutoSellDelay`
- `BRIDGE CONTRACT -> IApiBridge.SetAutoSellDelay`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetAutoSellDelay(value: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay(value: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay(value: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.AutoSellDelay = Math.Max(0, Arg(0)); bridge.SetAutoSellDelay(state.AutoSellDelay); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-setbadlocation"></a>
### `UO.SetBadLocation`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetBadLocation(X: Variant, Y: Variant) -> Variant
```

**Описание**

UO.SetBadLocation — function, зареєстрований поточним runtime InjectionScript. Параметри: X: Variant, Y: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetBadLocation"]; ARGUMENT -&gt; position 1 X; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `X` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 1 X; read by Arg |
| `Y` | `Variant` | да | — | integer world coordinate in the active map; Z is signed height | ARGUMENT -&gt; position 2 Y; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetBadLocation(UO.GetX(self), UO.GetY(self))
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetBadLocation"]`
- `ARGUMENT -> position 1 X; read by Arg`
- `ARGUMENT -> position 2 Y; read by Arg`
- `STATE -> InjectionApiState.BadLocations`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.BadLocations.Add(Arg(0) + "," + Arg(1)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setcatchbag"></a>
### `UO.SetCatchBag`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetCatchBag()
UO.SetCatchBag(container: Variant)
```

**Описание**

UO.SetCatchBag — command, зареєстрований поточним runtime InjectionScript. Параметри: container: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["SetCatchBag"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `container` | `Variant` | нет | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 1 container: consumed by the SetCatchBag branch |

**Пример Yoko Script**

```vb
UO.SetCatchBag(backpack)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["SetCatchBag"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT -> position 1 container: consumed by the SetCatchBag branch`

</details>

---

<a id="api-uo-setdefault"></a>
### `UO.SetDefault`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetDefault(name: Variant, object: Variant)
```

**Описание**

UO.SetDefault — command, зареєстрований поточним runtime InjectionScript. Параметри: name: Variant, object: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["SetDefault"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 name: consumed by the SetDefault branch |
| `object` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 2 object: consumed by the SetDefault branch |

**Пример Yoko Script**

```vb
UO.SetDefault('savedObject', self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["SetDefault"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 name: consumed by the SetDefault branch`
- `ARGUMENT -> position 2 object: consumed by the SetDefault branch`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-seteasyuo"></a>
### `UO.SetEasyUO`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetEasyUO(number: Variant, value: Variant)
```

**Описание**

UO.SetEasyUO — command, зареєстрований поточним runtime InjectionScript. Параметри: number: Variant, value: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SetEasyUO; ARGUMENT CONTRACT -&gt; position 1 number; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 value; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `number` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 number; consumed by the registered native delegate in its declared positional order as Variant |
| `value` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 value; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.SetEasyUO(1, 1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SetEasyUO`
- `ARGUMENT CONTRACT -> position 1 number; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 value; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetEasyUO(number: InjectionValue, value: InjectionValue)`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetEasyUO(number: Int32, value: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO(number: Int32, value: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO(number: Int32, value: String)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setevent"></a>
### `UO.SetEvent`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetEvent(name: Variant, stateValue: Variant)
UO.SetEvent(name: Variant, stateValue: Variant, repeat: Variant)
UO.SetEvent(nameValue: Variant, stateValue: Variant, repeatValue: Variant, subNameValue: Variant)
```

**Описание**

UO.SetEvent — command, зареєстрований поточним runtime InjectionScript. Параметри: nameValue: Variant, stateValue: Variant, repeatValue: Variant, subNameValue: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SetEvent; ARGUMENT CONTRACT -&gt; position 1 nameValue; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 stateValue; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `nameValue` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as Variant |
| `stateValue` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 2 stateValue; consumed by the registered native delegate in its declared positional order as Variant |
| `repeatValue` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 3 repeat; consumed by the registered native delegate in its declared positional order as Variant |
| `subNameValue` | `Variant` | нет | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 4 subNameValue; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.SetEvent('savedObject', all, 1, 'savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SetEvent`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 2 stateValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetEvent(name: InjectionValue, stateValue: InjectionValue)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`
- `ARGUMENT CONTRACT -> position 3 repeat; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetEvent(name: InjectionValue, stateValue: InjectionValue, repeat: InjectionValue)`
- `ARGUMENT CONTRACT -> position 1 nameValue; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 3 repeatValue; consumed by the registered native delegate in its declared positional order as Variant`
- `ARGUMENT CONTRACT -> position 4 subNameValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetEvent(nameValue: InjectionValue, stateValue: InjectionValue, repeatValue: InjectionValue, subNameValue: InjectionValue)`

</details>

---

<a id="api-uo-seteventproc"></a>
### `UO.SetEventProc`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetEventProc(Eventname: Variant, Procname: Variant) -> Variant
```

**Описание**

UO.SetEventProc — function, зареєстрований поточним runtime InjectionScript. Параметри: Eventname: Variant, Procname: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetEventProc"]; ARGUMENT -&gt; position 1 Eventname; read by arguments[].

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Eventname` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 Eventname; read by arguments[] |
| `Procname` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 Procname; read by arguments[] |

**Пример Yoko Script**

```vb
VAR value = UO.SetEventProc('savedObject', 'savedObject')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetEventProc"]`
- `ARGUMENT -> position 1 Eventname; read by arguments[]`
- `ARGUMENT -> position 2 Procname; read by arguments[]`
- `CALL -> InjectionApiUO.SetEvent`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> SetEvent(arguments[0], InjectionValue.True, InjectionValue.Zero, arguments[1]); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setrec"></a>
### `UO.SetRec`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetRec()
```

**Описание**

UO.SetRec — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["SetRec"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.SetRec()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["SetRec"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setseason"></a>
### `UO.SetSeason`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetSeason(season: Variant)
```

**Описание**

UO.SetSeason — command, зареєстрований поточним runtime InjectionScript. Параметри: season: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["SetSeason"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `season` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 season: consumed by the SetSeason branch |

**Пример Yoko Script**

```vb
UO.SetSeason(1)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["SetSeason"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 season: consumed by the SetSeason branch`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetSeason(season: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason(season: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason(season: Int32)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setshowz"></a>
### `UO.SetShowZ`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetShowZ(stateValue: Variant)
```

**Описание**

UO.SetShowZ — command, зареєстрований поточним runtime InjectionScript. Параметри: stateValue: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.SetShowZ; ARGUMENT CONTRACT -&gt; position 1 stateValue; consumed by the registered native delegate in its declared positional order as Variant; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.SetShowZ(stateValue: InjectionValue).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `stateValue` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT CONTRACT -&gt; position 1 stateValue; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
UO.SetShowZ(all)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.SetShowZ`
- `ARGUMENT CONTRACT -> position 1 stateValue; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.SetShowZ(stateValue: InjectionValue)`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-setsilentmode"></a>
### `UO.SetSilentMode`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetSilentMode(Value: Variant) -> Variant
```

**Описание**

UO.SetSilentMode — function, зареєстрований поточним runtime InjectionScript. Параметри: Value: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetSilentMode"]; ARGUMENT -&gt; position 1 Value; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `Value` | `Variant` | да | — | TRUE \| FALSE \| 1 \| 0 (TRUE/1 enables; FALSE/0 disables; no quotes) | ARGUMENT -&gt; position 1 Value; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetSilentMode(TRUE)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetSilentMode"]`
- `ARGUMENT -> position 1 Value; read by Arg`
- `STATE -> InjectionApiState.SilentMode`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setstatlockstate"></a>
### `UO.SetStatLockState`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetStatLockState(statNum: Variant, statState: Variant) -> Variant
```

**Описание**

UO.SetStatLockState — function, зареєстрований поточним runtime InjectionScript. Параметри: statNum: Variant, statState: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetStatLockState"]; ARGUMENT -&gt; position 1 statNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `statNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 statNum; read by Arg |
| `statState` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 statState; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetStatLockState(1, all)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetStatLockState"]`
- `ARGUMENT -> position 1 statNum; read by Arg`
- `ARGUMENT -> position 2 statState; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.SetStatLockState`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetStatLockState(stat: Int32, state: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState(stat: Int32, state: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState(stat: Int32, state: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-setstatstate"></a>
### `UO.SetStatState`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.SetStatState(statNum: Variant, statState: Variant) -> Variant
```

**Описание**

UO.SetStatState — function, зареєстрований поточним runtime InjectionScript. Параметри: statNum: Variant, statState: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["SetStatState"]; ARGUMENT -&gt; position 1 statNum; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `statNum` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 statNum; read by Arg |
| `statState` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 2 statState; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.SetStatState(1, all)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["SetStatState"]`
- `ARGUMENT -> position 1 statNum; read by Arg`
- `ARGUMENT -> position 2 statState; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.SetStatLockState`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.SetStatLockState(stat: Int32, state: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState(stat: Int32, state: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState(stat: Int32, state: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-shardname"></a>
### `UO.ShardName`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ShardName() -> Variant
```

**Описание**

UO.ShardName — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ShardName"]; BRIDGE CONTRACT -&gt; IApiBridge.ShardName.


**Пример Yoko Script**

```vb
VAR value = UO.ShardName()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ShardName"]`
- `BRIDGE CONTRACT -> IApiBridge.ShardName`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ShardName: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_ShardName()`
- `RESULT -> new InjectionValue(bridge.ShardName)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.ShardName);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-shutdownwindows"></a>
### `UO.ShutdownWindows`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ShutdownWindows(state: Variant)
```

**Описание**

UO.ShutdownWindows — command, зареєстрований поточним runtime InjectionScript. Параметри: state: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["ShutdownWindows"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `state` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 state: consumed by the ShutdownWindows branch |

**Пример Yoko Script**

```vb
UO.ShutdownWindows(all)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["ShutdownWindows"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 state: consumed by the ShutdownWindows branch`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-snap"></a>
### `UO.Snap`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Snap()
UO.Snap(name: String)
```

**Описание**

UO.Snap — command, зареєстрований поточним runtime InjectionScript. Параметри: name: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.Snap; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.Snap(name: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | нет | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.Snap('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Snap`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Snap()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Snap(name: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap(name: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap(name: String)`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Snap(name: String)`

</details>

---

<a id="api-uo-snoop"></a>
### `UO.Snoop`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Snoop()
UO.Snoop(container: Variant)
```

**Описание**

UO.Snoop — command, зареєстрований поточним runtime InjectionScript. Параметри: container: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Snoop"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `container` | `Variant` | нет | — | backpack \| ground \| self \| saved object name \| hexadecimal or decimal serial \| -1 | ARGUMENT -&gt; position 1 container: consumed by the Snoop branch |

**Пример Yoko Script**

```vb
UO.Snoop(backpack)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Snoop"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`
- `ARGUMENT -> position 1 container: consumed by the Snoop branch`

</details>

---

<a id="api-uo-sound"></a>
### `UO.Sound`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Sound(soundId: Variant)
```

**Описание**

UO.Sound — command, зареєстрований поточним runtime InjectionScript. Параметри: soundId: Variant. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Sound"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `soundId` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 soundId: consumed by the Sound branch |

**Пример Yoko Script**

```vb
UO.Sound(self)
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Sound"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `ARGUMENT -> position 1 soundId: consumed by the Sound branch`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-stealthcnt"></a>
### `UO.StealthCnt`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.StealthCnt() -> Integer
```

**Описание**

UO.StealthCnt — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.StealthCnt; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.StealthCnt(); BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.StealthCnt().


**Пример Yoko Script**

```vb
VAR value = UO.StealthCnt()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.StealthCnt`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.StealthCnt()`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.StealthCnt()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-stealthinfo"></a>
### `UO.StealthInfo`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.StealthInfo() -> Variant
```

**Описание**

UO.StealthInfo — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["StealthInfo"]; BRIDGE CONTRACT -&gt; IApiBridge.ClientPath.


**Пример Yoko Script**

```vb
VAR value = UO.StealthInfo()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["StealthInfo"]`
- `BRIDGE CONTRACT -> IApiBridge.ClientPath`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ClientPath: String`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath: String`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_ClientPath()`
- `RESULT -> new InjectionValue(new[] { new InjectionValue("ClassicUO Yoko Injection"), new InjectionValue("1.0"), new InjectionValue(bridge.ClientPath) })`
- `BRANCH LOGIC -> return new InjectionValue(new[] { new InjectionValue("ClassicUO Yoko Injection"), new InjectionValue("1.0"), new InjectionValue(bridge.ClientPath) });`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-str"></a>
### `UO.Str`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `зависит от перегрузки: Integer | Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Str() -> Variant
UO.Str -> Integer
```

**Описание**

str — function, зареєстрований поточним runtime InjectionScript. Параметри: value: Decimal. Повертає: String. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InternalSubrutines.Str; ARGUMENT CONTRACT -&gt; position 1 value; consumed by the registered native delegate in its declared positional order as Decimal; BRIDGE CONTRACT -&gt; InjectionScript.Runtime.IApiBridge.Strength: Int32.


**Пример Yoko Script**

```vb
VAR value = UO.Str
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["Str"]`
- `BRIDGE CONTRACT -> IApiBridge.Strength`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Strength: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Strength()`
- `RESULT -> new InjectionValue(bridge.Strength)`
- `BRANCH LOGIC -> return new InjectionValue(bridge.Strength);`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.Str()`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`
- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.Str`

</details>

---

<a id="api-uo-ticksanim"></a>
### `UO.TicksAnim`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TicksAnim() -> Integer
```

**Описание**

UO.TicksAnim — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TicksAnim; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TicksAnim(); DATA -&gt; InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method.


**Пример Yoko Script**

```vb
VAR value = UO.TicksAnim()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TicksAnim`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TicksAnim()`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-uo-ticksuse"></a>
### `UO.TicksUse`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.TicksUse() -> Integer
```

**Описание**

UO.TicksUse — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.TicksUse; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.TicksUse(); DATA -&gt; script arguments -&gt; ClassicUO GameActions/client state -&gt; server packet or local client action.


**Пример Yoko Script**

```vb
VAR value = UO.TicksUse()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.TicksUse`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.TicksUse()`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-togglefly"></a>
### `UO.ToggleFly`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.ToggleFly() -> Variant
```

**Описание**

UO.ToggleFly — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["ToggleFly"]; BRIDGE CONTRACT -&gt; IApiBridge.ToggleFly.


**Пример Yoko Script**

```vb
VAR value = UO.ToggleFly()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["ToggleFly"]`
- `BRIDGE CONTRACT -> IApiBridge.ToggleFly`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.ToggleFly()`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly()`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly()`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.ToggleFly(); return InjectionValue.Unit;`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-unsetarm"></a>
### `UO.UnsetArm`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UnsetArm(name: String)
```

**Описание**

UO.UnsetArm — command, зареєстрований поточним runtime InjectionScript. Параметри: name: String. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.UnsetArm; ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InjectionApiUO.UnsetArm(name: String).

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `name` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 name; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
UO.UnsetArm('savedObject')
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UnsetArm`
- `ARGUMENT CONTRACT -> position 1 name; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UnsetArm(name: String)`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-unsetcatchbag"></a>
### `UO.UnsetCatchBag`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UnsetCatchBag()
```

**Описание**

UO.UnsetCatchBag — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["UnsetCatchBag"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.UnsetCatchBag()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["UnsetCatchBag"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript runtime state and the persistent Yoko character/profile store`

</details>

---

<a id="api-uo-usefromground"></a>
### `UO.UseFromGround`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Integer`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseFromGround(type: Variant) -> Integer
UO.UseFromGround(type: Variant, color: Variant) -> Integer
```

**Описание**

UO.UseFromGround — function, зареєстрований поточним runtime InjectionScript. Параметри: type: Variant, color: Variant. Повертає: Integer. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO.UseFromGround; ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant; ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `type` | `Variant` | да | — | 0x0000..0xFFFF \| decimal graphic \| -1/0xFFFF wildcard where supported | ARGUMENT CONTRACT -&gt; position 1 type; consumed by the registered native delegate in its declared positional order as Variant |
| `color` | `Variant` | нет | — | -1 (any) \| 0x0000..0xFFFF \| decimal hue | ARGUMENT CONTRACT -&gt; position 2 color; consumed by the registered native delegate in its declared positional order as Variant |

**Пример Yoko Script**

```vb
VAR value = UO.UseFromGround(0x0F43, -1)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO.UseFromGround`
- `ARGUMENT CONTRACT -> position 1 type; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseFromGround(type: InjectionValue)`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`
- `ARGUMENT CONTRACT -> position 2 color; consumed by the registered native delegate in its declared positional order as Variant`
- `SCRIPT API -> InjectionScript.Runtime.InjectionApiUO.UseFromGround(type: InjectionValue, color: InjectionValue)`

</details>

---

<a id="api-uo-useotherpaperdollscroll"></a>
### `UO.UseOtherPaperdollScroll`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseOtherPaperdollScroll(ObjID: Variant) -> Variant
```

**Описание**

UO.UseOtherPaperdollScroll — function, зареєстрований поточним runtime InjectionScript. Параметри: ObjID: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UseOtherPaperdollScroll"]; ARGUMENT -&gt; position 1 ObjID; read by Arg.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `ObjID` | `Variant` | да | — | self \| backpack \| lasttarget \| saved object name \| 0x40000001 \| decimal serial | ARGUMENT -&gt; position 1 ObjID; read by Arg |

**Пример Yoko Script**

```vb
VAR value = UO.UseOtherPaperdollScroll(self)
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UseOtherPaperdollScroll"]`
- `ARGUMENT -> position 1 ObjID; read by Arg`
- `BRIDGE CONTRACT -> IApiBridge.UseObject`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UseObject(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject(id: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.UseObject(Arg(0)); return InjectionValue.Unit;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-useproxy"></a>
### `UO.UseProxy`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseProxy() -> Variant
```

**Описание**

UO.UseProxy — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UseProxy"]; RESULT -&gt; new InjectionValue(0).


**Пример Yoko Script**

```vb
VAR value = UO.UseProxy()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UseProxy"]`
- `RESULT -> new InjectionValue(0)`
- `BRANCH LOGIC -> return new InjectionValue(0);`
- `DATA -> ClassicUO World.Player / World.Items / World.Mobiles live state received from the server`

</details>

---

<a id="api-uo-userec"></a>
### `UO.UseRec`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseRec()
```

**Описание**

UO.UseRec — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["UseRec"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.UseRec()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["UseRec"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-useselfpaperdollscroll"></a>
### `UO.UseSelfPaperdollScroll`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseSelfPaperdollScroll() -> Variant
```

**Описание**

UO.UseSelfPaperdollScroll — function, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UseSelfPaperdollScroll"]; BRIDGE CONTRACT -&gt; IApiBridge.Self.


**Пример Yoko Script**

```vb
VAR value = UO.UseSelfPaperdollScroll()
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UseSelfPaperdollScroll"]`
- `BRIDGE CONTRACT -> IApiBridge.Self`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.Self: Int32`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self: Int32`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.get_Self()`
- `BRIDGE CONTRACT -> IApiBridge.UseObject`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UseObject(id: Int32)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject(id: Int32)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject(id: Int32)`
- `RESULT -> InjectionValue.Unit`
- `BRANCH LOGIC -> bridge.UseObject(bridge.Self); return InjectionValue.Unit;`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-usevirtue"></a>
### `UO.UseVirtue`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.UseVirtue(VirtueName: Variant) -> Variant
```

**Описание**

UO.UseVirtue — function, зареєстрований поточним runtime InjectionScript. Параметри: VirtueName: Variant. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass30_0.&lt;RegisterStealthCompatibility&gt;b__0; DISPATCH -&gt; InjectionApiUO.ExecuteStealthCompatibility["UseVirtue"]; ARGUMENT -&gt; position 1 VirtueName; read by Text.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `VirtueName` | `Variant` | да | — | value compatible with the declared Variant type; see the command description and runtime-use route | ARGUMENT -&gt; position 1 VirtueName; read by Text |

**Пример Yoko Script**

```vb
VAR value = UO.UseVirtue('savedObject')
UO.Print('Value: ' + CStr(value))
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass30_0.<RegisterStealthCompatibility>b__0`
- `DISPATCH -> InjectionApiUO.ExecuteStealthCompatibility["UseVirtue"]`
- `ARGUMENT -> position 1 VirtueName; read by Text`
- `BRIDGE CONTRACT -> IApiBridge.UseVirtue`
- `BRIDGE CONTRACT -> InjectionScript.Runtime.IApiBridge.UseVirtue(nameOrId: String)`
- `CLASSICUO -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue(nameOrId: String)`
- `CALL -> ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue(nameOrId: String)`
- `RESULT -> new InjectionValue(bridge.UseVirtue(Text(0)))`
- `BRANCH LOGIC -> return new InjectionValue(bridge.UseVirtue(Text(0)));`
- `DATA -> script arguments -> ClassicUO GameActions/client state -> server packet or local client action`

</details>

---

<a id="api-uo-version"></a>
### `UO.Version`

- **Тип:** `Command`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Unit`
- **Результат:** No value; the command performs its registered action.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
UO.Version()
```

**Описание**

UO.Version — command, зареєстрований поточним runtime InjectionScript. Параметри: none. Повертає: Unit. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InjectionApiUO+&lt;&gt;c__DisplayClass48_0.&lt;RegisterLegacyManualAliases&gt;b__1; DISPATCH -&gt; InjectionApiUO.ExecuteLegacyManualAlias["Version"]; DATA -&gt; ClassicUO client bridge and Yoko persistent runtime state.


**Пример Yoko Script**

```vb
UO.Version()
UO.Print('Command completed.')
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InjectionApiUO+<>c__DisplayClass48_0.<RegisterLegacyManualAliases>b__1`
- `DISPATCH -> InjectionApiUO.ExecuteLegacyManualAlias["Version"]`
- `DATA -> ClassicUO client bridge and Yoko persistent runtime state`
- `RESULT -> Unit/void; inspect the documented client effect`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

<a id="api-val"></a>
### `val`

- **Тип:** `Function`
- **Namespace:** `Yoko.Runtime`
- **Возвращает:** `Variant`
- **Результат:** Typed value produced by the registered runtime implementation.
- **Регистрация:** `InjectionScript runtime`

**Точные зарегистрированные сигнатуры**

```text
val(str: String) -> Variant
```

**Описание**

val — function, зареєстрований поточним runtime InjectionScript. Параметри: str: String. Повертає: Variant. Маршрут runtime: REGISTERED -&gt; InjectionScript.Runtime.InternalSubrutines.Val; ARGUMENT CONTRACT -&gt; position 1 str; consumed by the registered native delegate in its declared positional order as String; SCRIPT API -&gt; InjectionScript.Runtime.InternalSubrutines.Val.

**Параметры**

| Имя | Тип | Обязателен во всех перегрузках | По умолчанию | Допустимые значения | Назначение в Runtime |
| --- | --- | --- | --- | --- | --- |
| `str` | `String` | да | — | quoted text, for example 'value' | ARGUMENT CONTRACT -&gt; position 1 str; consumed by the registered native delegate in its declared positional order as String |

**Пример Yoko Script**

```vb
VAR text = val('value')
IF Len(text) > 0 THEN
    UO.Print(text)
ELSE
    UO.Print('No text returned')
END IF
```

<details>
<summary>Технический маршрут Runtime, вызовы и ссылки</summary>

**Runtime route / dependencies**

- `REGISTERED -> InjectionScript.Runtime.InternalSubrutines.Val`
- `ARGUMENT CONTRACT -> position 1 str; consumed by the registered native delegate in its declared positional order as String`
- `SCRIPT API -> InjectionScript.Runtime.InternalSubrutines.Val`
- `DATA -> InjectionScript interpreter arguments, globals, runtime state, and the registered implementation method`

</details>

---

