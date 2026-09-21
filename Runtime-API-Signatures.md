# Signatures

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Это формы вызова из реестра. `Any` означает динамическое значение, а не произвольный допустимый аргумент. Значение каждого параметра и результат описаны в карточке.

## BASIC built-ins


### [Abs](API-Abs)

```text
Abs(value:Any) -> Any
```


### [ArrayContains](API-ArrayContains)

```text
ArrayContains(array:Any, pattern:Any) -> Integer
```


### [ASC](API-ASC)

```text
ASC(value:String) -> Integer
ASC(text:String, defaultValue:Integer) -> Integer
```


### [Atn](API-Atn)

```text
Atn(number:Any) -> Decimal
```


### [BasicMod](API-BasicMod)

```text
BasicMod(numerator:Integer, denominator:Integer) -> Integer
```


### [BasicXor](API-BasicXor)

```text
BasicXor(left:Any, right:Any) -> Integer
```


### [CBool](API-CBool)

```text
CBool(value:Any) -> Integer
```


### [CDbl](API-CDbl)

```text
CDbl(value:Any) -> Decimal
```


### [Chr](API-Chr)

```text
Chr(value:Integer) -> String
```


### [CInt](API-CInt)

```text
CInt(value:Any) -> Integer
```


### [CLng](API-CLng)

```text
CLng(value:Any) -> Integer
```


### [contains](API-contains)

```text
contains(collection:Any, flag:Any) -> Integer
```


### [Cos](API-Cos)

```text
Cos(radians:Any) -> Decimal
```


### [CreateTimer](API-CreateTimer)

```text
CreateTimer(milliseconds:Any, handler:Any) -> Object
CreateTimer(milliseconds:Any, handler:Any, repeating:Any) -> Object
```


### [CSng](API-CSng)

```text
CSng(value:Any) -> Decimal
```


### [CStr](API-CStr)

```text
CStr(value:Any) -> String
```


### [Delay](API-Delay)

```text
Delay(milliseconds:Any) -> Object
```


### [Dictionary](API-Dictionary)

```text
Dictionary() -> Object
Dictionary(source:Any) -> Object
```


### [Exp](API-Exp)

```text
Exp(power:Any) -> Decimal
```


### [File](API-File)

```text
File(fileName:Any) -> Any
```


### [Fix](API-Fix)

```text
Fix(value:Any) -> Integer
```


### [GetArrayLength](API-GetArrayLength)

```text
GetArrayLength(arg:Any) -> Any
```


### [GetWord](API-GetWord)

```text
GetWord(value:String, wordIndex:Integer) -> String
GetWord(value:String, wordIndex:Integer, delimiter:String) -> String
```


### [GetWordCount](API-GetWordCount)

```text
GetWordCount(value:String) -> Integer
GetWordCount(value:String, delimiter:String) -> Integer
```


### [Hex](API-Hex)

```text
Hex(value:Integer) -> String
```


### [InStr](API-InStr)

```text
InStr(value:String, search:String) -> Integer
InStr(start:Integer, value:String, search:String) -> Integer
```


### [InStrRev](API-InStrRev)

```text
InStrRev(value:String, search:String) -> Integer
```


### [Int](API-Int)

```text
Int(value:Any) -> Integer
```


### [IsNumeric](API-IsNumeric)

```text
IsNumeric(value:Any) -> Integer
```


### [JsonBoolean](API-JsonBoolean)

```text
JsonBoolean(value:Any) -> Object
```


### [JsonKind](API-JsonKind)

```text
JsonKind(value:Any) -> String
```


### [JsonLoad](API-JsonLoad)

```text
JsonLoad(fileName:String) -> Any
JsonLoad(fileName:String, defaultValue:Any) -> Any
```


### [JsonNull](API-JsonNull)

```text
JsonNull() -> Object
```


### [JsonParse](API-JsonParse)

```text
JsonParse(text:String) -> Any
```


### [JsonSave](API-JsonSave)

```text
JsonSave(fileName:String, value:Any) -> Unit
JsonSave(fileName:String, value:Any, indented:Integer) -> Unit
```


### [JsonStringify](API-JsonStringify)

```text
JsonStringify(value:Any) -> String
JsonStringify(value:Any, indented:Integer) -> String
```


### [LCase](API-LCase)

```text
LCase(value:String) -> String
```


### [left](API-left)

```text
left(str:String, length:Integer) -> String
```


### [len](API-len)

```text
len(value:String) -> Integer
len(value:Integer) -> Integer
len(value:Decimal) -> Integer
```


### [List](API-List)

```text
List() -> Object
List(source:Any) -> Object
```


### [Log](API-Log)

```text
Log(number:Any) -> Decimal
```


### [LTrim](API-LTrim)

```text
LTrim(value:String) -> String
```


### [MemoryStream](API-MemoryStream)

```text
MemoryStream() -> Any
```


### [message](API-message)

```text
message(text:String) -> Unit
```


### [messagebox](API-messagebox)

```text
messagebox(text:String) -> Unit
```


### [mid](API-mid)

```text
mid(value:String, start:Integer) -> String
mid(str:String, start:Integer, length:Integer) -> String
```


### [Now](API-Now)

```text
Now() -> Integer
```


### [remain](API-remain)

```text
remain() -> Integer
```


### [Replace](API-Replace)

```text
Replace(value:String, search:String, replacement:String) -> String
```


### [RGB](API-RGB)

```text
RGB(red:Integer, green:Integer, blue:Integer) -> Integer
```


### [right](API-right)

```text
right(str:String, length:Integer) -> String
```


### [Rnd](API-Rnd)

```text
Rnd() -> Decimal
Rnd(seedMode:Any) -> Decimal
```


### [Round](API-Round)

```text
Round(value:Any) -> Any
Round(number:Any, digits:Any) -> Decimal
```


### [RTrim](API-RTrim)

```text
RTrim(value:String) -> String
```


### [Sgn](API-Sgn)

```text
Sgn(value:Any) -> Integer
```


### [Sin](API-Sin)

```text
Sin(radians:Any) -> Decimal
```


### [sleep](API-sleep)

```text
sleep(ms:Integer) -> Unit
```


### [Space](API-Space)

```text
Space(count:Integer) -> String
```


### [Sqr](API-Sqr)

```text
Sqr(number:Any) -> Decimal
```


### [str](API-Str)

```text
str(value:Integer) -> String
str(value:Decimal) -> String
str(value:String) -> String
```


### [StrComp](API-StrComp)

```text
StrComp(left:String, right:String) -> Integer
```


### [String](API-String)

```text
String(count:Integer, value:String) -> String
String(count:Integer, characterCode:Integer) -> String
```


### [Tan](API-Tan)

```text
Tan(radians:Any) -> Decimal
```


### [Timer](API-Timer)

```text
Timer() -> Decimal
```


### [Trim](API-Trim)

```text
Trim(value:String) -> String
```


### [UCase](API-UCase)

```text
UCase(value:String) -> String
```


### [val](API-val)

```text
val(str:String) -> Any
```


### [wait](API-wait)

```text
wait(ms:Integer) -> Unit
```


## UO API


### [UO.ActivateHandle](API-UO-ActivateHandle)

```text
UO.ActivateHandle() -> Unit
```


### [UO.AddChatUserIgnore](API-UO-AddChatUserIgnore)

```text
UO.AddChatUserIgnore(UserName:Any) -> Unit
```


### [UO.AddDir](API-UO-AddDir)

```text
UO.AddDir(directions:Any) -> Unit
```


### [UO.AddFigure](API-UO-AddFigure)

```text
UO.AddFigure(Figure:Any) -> Any
```


### [UO.AddFindList](API-UO-AddFindList)

```text
UO.AddFindList(list:Any, type:Any) -> Unit
UO.AddFindList(list:Any, type:Any, color:Any) -> Unit
```


### [UO.AddGate](API-UO-AddGate)

```text
UO.AddGate(bookSerial:Any) -> Unit
```


### [UO.AddGumpIgnoreByID](API-UO-AddGumpIgnoreByID)

```text
UO.AddGumpIgnoreByID(ID:Any) -> Unit
```


### [UO.AddGumpIgnoreBySerial](API-UO-AddGumpIgnoreBySerial)

```text
UO.AddGumpIgnoreBySerial(Serial:Any) -> Unit
```


### [UO.AddIgnoreList](API-UO-AddIgnoreList)

```text
UO.AddIgnoreList(list:Any, type:Any) -> Unit
UO.AddIgnoreList(list:Any, type:Any, color:Any) -> Unit
```


### [UO.AddJournalIgnore](API-UO-AddJournalIgnore)

```text
UO.AddJournalIgnore(Str:Any) -> Unit
```


### [UO.AddObject](API-UO-AddObject)

```text
UO.AddObject(name:String) -> Unit
UO.AddObject(name:Any, objectRawId:Any) -> Unit
```


### [UO.AddRecall](API-UO-AddRecall)

```text
UO.AddRecall(bookSerial:Any) -> Unit
```


### [UO.AddStep](API-UO-AddStep)

```text
UO.AddStep(directions:Any) -> Unit
```


### [UO.AddToJournal](API-UO-AddToJournal)

```text
UO.AddToJournal(Text:Any) -> Unit
```


### [UO.AddToSystemJournal](API-UO-AddToSystemJournal)

```text
UO.AddToSystemJournal(Text:Any) -> Unit
```


### [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx)

```text
UO.AddToSystemJournalEx(Text:Any, TextColor:Any, BGColor:Any, FontSize:Any, FontName:Any) -> Unit
```


### [UO.AddType](API-UO-AddType)

```text
UO.AddType(name:Any) -> Unit
UO.AddType(name:Any, type:Any) -> Unit
```


### [UO.AddUserStatic](API-UO-AddUserStatic)

```text
UO.AddUserStatic(StaticItem:Any, WorldNum:Any) -> Any
UO.AddUserStatic(graphic:Any, x:Any, y:Any, z:Any, hue:Any, map:Any) -> Integer
```


### [UO.Alarm](API-UO-Alarm)

```text
UO.Alarm() -> Unit
```


### [UO.Alive](API-UO-Alive)

```text
UO.Alive() -> Integer
UO.Alive(value:Any) -> Integer
```


### [UO.AllPrice](API-UO-AllPrice)

```text
UO.AllPrice() -> Unit
UO.AllPrice(price:Any) -> Unit
UO.AllPrice(price:Any, type:Any) -> Unit
```


### [UO.AlwaysRun](API-UO-AlwaysRun)

```text
UO.AlwaysRun() -> Integer
UO.AlwaysRun(enabled:Integer) -> Unit
```


### [UO.ApiNameExists](API-UO-ApiNameExists)

```text
UO.ApiNameExists(name:String) -> Integer
```


### [UO.ApiParameterExists](API-UO-ApiParameterExists)

```text
UO.ApiParameterExists(name:String) -> Integer
```


### [UO.ApiSignatureExists](API-UO-ApiSignatureExists)

```text
UO.ApiSignatureExists(name:String, argumentCount:Integer) -> Integer
```


### [UO.Arm](API-UO-Arm)

```text
UO.Arm(name:String) -> Unit
```


### [UO.Armor](API-UO-Armor)

```text
UO.Armor() -> Integer
```


### [UO.Attack](API-UO-Attack)

```text
UO.Attack(id:String) -> Unit
UO.Attack(id:Integer) -> Unit
UO.Attack(ObjID:Any) -> Unit
```


### [UO.AttackNearest](API-UO-AttackNearest)

```text
UO.AttackNearest(notoriety:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any, visibleOnly:Any) -> Integer
```


### [UO.AutoBuy](API-UO-AutoBuy)

```text
UO.AutoBuy(ItemType:Any, ItemColor:Any, Quantity:Any) -> Unit
```


### [UO.AutoBuyEx](API-UO-AutoBuyEx)

```text
UO.AutoBuyEx(ItemType:Any, ItemColor:Any, Quantity:Any, Price:Any, Name:Any) -> Unit
```


### [UO.AutoMenu](API-UO-AutoMenu)

```text
UO.AutoMenu(prompt:Any, choice:Any) -> Unit
```


### [UO.AutoSell](API-UO-AutoSell)

```text
UO.AutoSell(ItemType:Any, ItemColor:Any, Quantity:Any) -> Unit
```


### [UO.Backpack](API-UO-Backpack)

```text
UO.Backpack() -> Integer
```


### [UO.BandageSelf](API-UO-BandageSelf)

```text
UO.BandageSelf() -> Unit
```


### [UO.BookClearText](API-UO-BookClearText)

```text
UO.BookClearText() -> Unit
```


### [UO.BookGetPageText](API-UO-BookGetPageText)

```text
UO.BookGetPageText(Page:Any) -> Any
```


### [UO.BookSetHeader](API-UO-BookSetHeader)

```text
UO.BookSetHeader(Title:Any, Author:Any) -> Unit
```


### [UO.BookSetPageText](API-UO-BookSetPageText)

```text
UO.BookSetPageText(Page:Any, Text:Any) -> Unit
```


### [UO.BookSetText](API-UO-BookSetText)

```text
UO.BookSetText(Text:Any) -> Unit
```


### [UO.Bow](API-UO-Bow)

```text
UO.Bow() -> Unit
```


### [UO.BoxHack](API-UO-BoxHack)

```text
UO.BoxHack() -> Unit
```


### [UO.Buy](API-UO-Buy)

```text
UO.Buy(type:Any) -> Unit
UO.Buy(type:Any, color:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any, name:Any) -> Unit
```


### [UO.CalcDir](API-UO-CalcDir)

```text
UO.CalcDir(Xfrom:Any, Yfrom:Any, Xto:Any, Yto:Any) -> Integer
```


### [UO.CallSub](API-UO-CallSub)

```text
UO.CallSub(subrutineName:String) -> Unit
```


### [UO.CancelAllMenuHooks](API-UO-CancelAllMenuHooks)

```text
UO.CancelAllMenuHooks() -> Unit
```


### [UO.CancelGump](API-UO-CancelGump)

```text
UO.CancelGump() -> Unit
UO.CancelGump(gumpId:Any) -> Unit
```


### [UO.CancelMenu](API-UO-CancelMenu)

```text
UO.CancelMenu() -> Unit
```


### [UO.CancelMove](API-UO-CancelMove)

```text
UO.CancelMove() -> Unit
```


### [UO.CancelTarget](API-UO-CancelTarget)

```text
UO.CancelTarget() -> Unit
```


### [UO.CancelTrade](API-UO-CancelTrade)

```text
UO.CancelTrade(TradeNum:Any) -> Any
```


### [UO.CancelWaitTarget](API-UO-CancelWaitTarget)

```text
UO.CancelWaitTarget() -> Unit
```


### [UO.CanChangeName](API-UO-CanChangeName)

```text
UO.CanChangeName(id:Any) -> Integer
```


### [UO.Cast](API-UO-Cast)

```text
UO.Cast(spellName:String) -> Integer
UO.Cast(SpellID:Any) -> Any
UO.Cast(spellName:Any, target:Any) -> Integer
UO.Cast(spell:Any, target:Any, distance:Any) -> Integer
UO.Cast(spell:Any, target:Any, distance:Any, notoriety:Any) -> Integer
UO.Cast(spell:Any, target:Any, distance:Any, notoriety:Any, nearest:Any) -> Integer
UO.Cast(spell:Any, target:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Integer
UO.Cast(spell:Any, target:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, wait:Any) -> Integer
```


### [UO.CastAbility](API-UO-CastAbility)

```text
UO.CastAbility(abilityName:String) -> Integer
UO.CastAbility(abilityId:Integer) -> Integer
```


### [UO.CastToObject](API-UO-CastToObject)

```text
UO.CastToObject(SpellName:Any, ObjID:Any) -> Any
```


### [UO.ChangeJournalLength](API-UO-ChangeJournalLength)

```text
UO.ChangeJournalLength(newLength:Any) -> Unit
```


### [UO.ChangeProfile](API-UO-ChangeProfile)

```text
UO.ChangeProfile(Name:Any) -> Any
```


### [UO.CharacterTitle](API-UO-CharacterTitle)

```text
UO.CharacterTitle() -> String
```


### [UO.CharName](API-UO-CharName)

```text
UO.CharName() -> Any
```


### [UO.CharPrint](API-UO-CharPrint)

```text
UO.CharPrint(color:Integer, msg:String) -> Unit
UO.CharPrint(color:String, msg:String) -> Unit
UO.CharPrint(id:Integer, color:Integer, msg:String) -> Unit
UO.CharPrint(id:Any, color:Any, msg:Any) -> Unit
```


### [UO.CharTitle](API-UO-CharTitle)

```text
UO.CharTitle() -> Any
```


### [UO.CheckLag](API-UO-CheckLag)

```text
UO.CheckLag() -> Integer
UO.CheckLag(timeoutMS:Any) -> Any
UO.CheckLag(timeout:Any, retries:Any) -> Integer
```


### [UO.CheckLOS](API-UO-CheckLOS)

```text
UO.CheckLOS(Xfrom:Any, Yfrom:Any, Zfrom:Any, Xto:Any, Yto:Any, Zto:Any, WorldNum:Any) -> Any
```


### [UO.CircleTrans](API-UO-CircleTrans)

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled:Integer) -> Unit
```


### [UO.ClearBadLocationList](API-UO-ClearBadLocationList)

```text
UO.ClearBadLocationList() -> Unit
```


### [UO.ClearBadObjectList](API-UO-ClearBadObjectList)

```text
UO.ClearBadObjectList() -> Unit
```


### [UO.ClearChatUserIgnore](API-UO-ClearChatUserIgnore)

```text
UO.ClearChatUserIgnore() -> Unit
```


### [UO.ClearContextMenu](API-UO-ClearContextMenu)

```text
UO.ClearContextMenu() -> Unit
```


### [UO.ClearFigures](API-UO-ClearFigures)

```text
UO.ClearFigures() -> Unit
```


### [UO.ClearFindList](API-UO-ClearFindList)

```text
UO.ClearFindList() -> Unit
UO.ClearFindList(list:Any) -> Unit
```


### [UO.ClearGumpsIgnore](API-UO-ClearGumpsIgnore)

```text
UO.ClearGumpsIgnore() -> Unit
```


### [UO.ClearIgnoreList](API-UO-ClearIgnoreList)

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```


### [UO.ClearInfoWindow](API-UO-ClearInfoWindow)

```text
UO.ClearInfoWindow() -> Unit
```


### [UO.ClearJournal](API-UO-ClearJournal)

```text
UO.ClearJournal() -> Unit
```


### [UO.ClearJournalIgnore](API-UO-ClearJournalIgnore)

```text
UO.ClearJournalIgnore() -> Unit
```


### [UO.ClearShopList](API-UO-ClearShopList)

```text
UO.ClearShopList() -> Unit
```


### [UO.ClearSystemJournal](API-UO-ClearSystemJournal)

```text
UO.ClearSystemJournal() -> Unit
```


### [UO.ClearUserStatics](API-UO-ClearUserStatics)

```text
UO.ClearUserStatics() -> Unit
```


### [UO.Click](API-UO-Click)

```text
UO.Click(name:Any) -> Unit
```


### [UO.ClickOnObject](API-UO-ClickOnObject)

```text
UO.ClickOnObject(ObjID:Any) -> Unit
```


### [UO.ClientHide](API-UO-ClientHide)

```text
UO.ClientHide(ObjID:Any) -> Any
```


### [UO.ClientMarkChar](API-UO-ClientMarkChar)

```text
UO.ClientMarkChar(actionIndex:Any, id:Any) -> Unit
```


### [UO.ClientPrint](API-UO-ClientPrint)

```text
UO.ClientPrint(Text:Any) -> Unit
```


### [UO.ClientPrintEx](API-UO-ClientPrintEx)

```text
UO.ClientPrintEx(SenderID:Any, Color:Any, Font:Any, Text:Any) -> Unit
```


### [UO.ClientRequestObjectTarget](API-UO-ClientRequestObjectTarget)

```text
UO.ClientRequestObjectTarget() -> Unit
```


### [UO.ClientRequestTileTarget](API-UO-ClientRequestTileTarget)

```text
UO.ClientRequestTileTarget() -> Unit
```


### [UO.ClientTargetResponse](API-UO-ClientTargetResponse)

```text
UO.ClientTargetResponse() -> Any
```


### [UO.ClientTargetResponsePresent](API-UO-ClientTargetResponsePresent)

```text
UO.ClientTargetResponsePresent() -> Any
```


### [UO.CloseClientGump](API-UO-CloseClientGump)

```text
UO.CloseClientGump(ID:Any) -> Unit
```


### [UO.CloseClientUIWindow](API-UO-CloseClientUIWindow)

```text
UO.CloseClientUIWindow(UIWindowType:Any, ID:Any) -> Unit
```


### [UO.CloseHandle](API-UO-CloseHandle)

```text
UO.CloseHandle() -> Unit
```


### [UO.CloseMenu](API-UO-CloseMenu)

```text
UO.CloseMenu() -> Unit
```


### [UO.CloseSimpleGump](API-UO-CloseSimpleGump)

```text
UO.CloseSimpleGump(GumpIndex:Any) -> Unit
```


### [UO.CloseUO](API-UO-CloseUO)

```text
UO.CloseUO() -> Unit
```


### [UO.ColdResist](API-UO-ColdResist)

```text
UO.ColdResist() -> Integer
```


### [UO.ColorPrint](API-UO-ColorPrint)

```text
UO.ColorPrint(color:Any, msg:Any) -> Unit
```


### [UO.ConColor](API-UO-ConColor)

```text
UO.ConColor(color:Any) -> Unit
```


### [UO.ConfirmTrade](API-UO-ConfirmTrade)

```text
UO.ConfirmTrade(TradeNum:Any) -> Any
```


### [UO.Connect](API-UO-Connect)

```text
UO.Connect() -> Unit
```


### [UO.Connected](API-UO-Connected)

```text
UO.Connected() -> Any
```


### [UO.ConnectedTime](API-UO-ConnectedTime)

```text
UO.ConnectedTime() -> Any
```


### [UO.ConsoleEntryReply](API-UO-ConsoleEntryReply)

```text
UO.ConsoleEntryReply(Text:Any) -> Unit
```


### [UO.ConsoleEntryUnicodeReply](API-UO-ConsoleEntryUnicodeReply)

```text
UO.ConsoleEntryUnicodeReply(Text:Any) -> Unit
```


### [UO.ConsolePrint](API-UO-ConsolePrint)

```text
UO.ConsolePrint(msg:Any) -> Unit
```


### [UO.ContainerOf](API-UO-ContainerOf)

```text
UO.ContainerOf(name:Any) -> String
```


### [UO.ContainerOff](API-UO-ContainerOff)

```text
UO.ContainerOff() -> Unit
```


### [UO.ConvertIntegerToFlags](API-UO-ConvertIntegerToFlags)

```text
UO.ConvertIntegerToFlags(Group:Any, Value:Any) -> Any
```


### [UO.Count](API-UO-Count)

```text
UO.Count(type:Any) -> Integer
UO.Count(type:Any, color:Any) -> Integer
UO.Count(type:Any, color:Any, container:Any) -> Integer
```


### [UO.CountEx](API-UO-CountEx)

```text
UO.CountEx(ObjType:Any, Color:Any, Container:Any) -> Integer
```


### [UO.CountGround](API-UO-CountGround)

```text
UO.CountGround(type:Any) -> Integer
UO.CountGround(type:Any, color:Any) -> Integer
```


### [UO.Date](API-UO-Date)

```text
UO.Date() -> Integer
```


### [UO.Dead](API-UO-Dead)

```text
UO.Dead() -> Integer
UO.Dead(id:Any) -> Integer
```


### [UO.DeleteFindList](API-UO-DeleteFindList)

```text
UO.DeleteFindList(list:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any, color:Any) -> Unit
```


### [UO.DeleteIgnoreList](API-UO-DeleteIgnoreList)

```text
UO.DeleteIgnoreList(list:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any) -> Unit
UO.DeleteIgnoreList(list:Any, type:Any, color:Any) -> Unit
```


### [UO.DeleteJournal](API-UO-DeleteJournal)

```text
UO.DeleteJournal() -> Unit
UO.DeleteJournal(text:Any) -> Unit
```


### [UO.DeleteObject](API-UO-DeleteObject)

```text
UO.DeleteObject(name:String) -> Unit
```


### [UO.Dex](API-UO-Dex)

```text
UO.Dex() -> Integer
```


### [UO.Dexterity](API-UO-Dexterity)

```text
UO.Dexterity() -> Integer
```


### [UO.Dir](API-UO-Dir)

```text
UO.Dir() -> Integer
```


### [UO.Direction](API-UO-Direction)

```text
UO.Direction() -> Integer
```


### [UO.Disarm](API-UO-Disarm)

```text
UO.Disarm() -> Integer
```


### [UO.Disconnect](API-UO-Disconnect)

```text
UO.Disconnect() -> Unit
```


### [UO.DisconnectedTime](API-UO-DisconnectedTime)

```text
UO.DisconnectedTime() -> Any
```


### [UO.Dismount](API-UO-Dismount)

```text
UO.Dismount() -> Unit
```


### [UO.Dist](API-UO-Dist)

```text
UO.Dist(Xfrom:Any, Yfrom:Any, Xto:Any, Yto:Any) -> Integer
```


### [UO.Drag](API-UO-Drag)

```text
UO.Drag(id:Any) -> Integer
UO.Drag(id:Any, amount:Any) -> Integer
UO.Drag(id:Any, amount:Any, timeout:Any) -> Integer
UO.Drag(fromX:Integer, fromY:Integer, toX:Integer, toY:Integer) -> Unit
```


### [UO.DragItem](API-UO-DragItem)

```text
UO.DragItem(ObjID:Any, Count:Any) -> Any
```


### [UO.Dress](API-UO-Dress)

```text
UO.Dress(name:String) -> Unit
```


### [UO.DressSavedSet](API-UO-DressSavedSet)

```text
UO.DressSavedSet() -> Any
```


### [UO.DressSpeed](API-UO-DressSpeed)

```text
UO.DressSpeed() -> Any
UO.DressSpeed(value:Any) -> Any
```


### [UO.Drop](API-UO-Drop)

```text
UO.Drop(object:Any) -> Integer
UO.Drop(object:Any, count:Any) -> Integer
UO.Drop(object:Any, count:Any, destination:Any) -> Integer
UO.Drop(ObjID:Any, Count:Any, X:Any, Y:Any, Z:Any) -> Any
```


### [UO.DropCheckCoord](API-UO-DropCheckCoord)

```text
UO.DropCheckCoord() -> Any
UO.DropCheckCoord(value:Any) -> Any
```


### [UO.DropDelay](API-UO-DropDelay)

```text
UO.DropDelay() -> Any
UO.DropDelay(value:Any) -> Any
```


### [UO.DropHere](API-UO-DropHere)

```text
UO.DropHere(object:Any) -> Integer
```


### [UO.DropItem](API-UO-DropItem)

```text
UO.DropItem(MoveIntoID:Any, X:Any, Y:Any, Z:Any) -> Any
```


### [UO.Dump](API-UO-Dump)

```text
UO.Dump() -> Unit
UO.Dump(object:Any) -> Unit
```


### [UO.Dye](API-UO-Dye)

```text
UO.Dye(dyeObject:Any) -> Unit
UO.Dye(dyeObject:Any, target:Any) -> Unit
```


### [UO.EasyObject](API-UO-EasyObject)

```text
UO.EasyObject(name:Any) -> Unit
UO.EasyObject(name:Any, object:Any) -> Unit
```


### [UO.EmoteAction](API-UO-EmoteAction)

```text
UO.EmoteAction(action:Any) -> Unit
```


### [UO.EmptyContainer](API-UO-EmptyContainer)

```text
UO.EmptyContainer(delay:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any, destination:Any) -> Integer
```


### [UO.EnergyResist](API-UO-EnergyResist)

```text
UO.EnergyResist() -> Integer
```


### [UO.Equip](API-UO-Equip)

```text
UO.Equip(layer:String, id:Integer) -> Integer
UO.Equip(layer:String, id:String) -> Integer
UO.Equip(Layer:Any, ObjID:Any) -> Any
```


### [UO.EquipDressSet](API-UO-EquipDressSet)

```text
UO.EquipDressSet() -> Any
```


### [UO.EquipItems](API-UO-EquipItems)

```text
UO.EquipItems(Items:Any) -> Any
```


### [UO.EquipLastWeapon](API-UO-EquipLastWeapon)

```text
UO.EquipLastWeapon() -> Unit
```


### [UO.EquipT](API-UO-EquipT)

```text
UO.EquipT(layer:Any, type:Any) -> Unit
UO.Equipt(layer:Integer, type:Integer) -> Integer
```


### [UO.EUO2ID](API-UO-EUO2ID)

```text
UO.EUO2ID(EUO:Any) -> Any
```


### [UO.EUO2Inj](API-UO-EUO2Inj)

```text
UO.EUO2Inj(easyValue:Any) -> String
```


### [UO.EUO2Type](API-UO-EUO2Type)

```text
UO.EUO2Type(EUO:Any) -> Any
```


### [UO.Exec](API-UO-Exec)

```text
UO.Exec(parameters:String) -> Unit
```


### [UO.Exists](API-UO-Exists)

```text
UO.Exists(id:Integer) -> Integer
UO.Exists(id:String) -> Integer
```


### [UO.ExtChangeProfile](API-UO-ExtChangeProfile)

```text
UO.ExtChangeProfile(ProfileName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any) -> Any
UO.ExtChangeProfile(ProfileName:Any, ShardName:Any, CharName:Any) -> Any
```


### [UO.ExtendedInfo](API-UO-ExtendedInfo)

```text
UO.ExtendedInfo() -> Any
```


### [UO.FillInfoWindow](API-UO-FillInfoWindow)

```text
UO.FillInfoWindow(S:Any) -> Unit
```


### [UO.FillNewWindow](API-UO-FillNewWindow)

```text
UO.FillNewWindow(S:Any) -> Unit
```


### [UO.FilterSpeech](API-UO-FilterSpeech)

```text
UO.FilterSpeech() -> Unit
UO.FilterSpeech(enabled:Any) -> Unit
```


### [UO.FilterWeather](API-UO-FilterWeather)

```text
UO.FilterWeather() -> Unit
UO.FilterWeather(enabled:Any) -> Unit
```


### [UO.FindAnyType](API-UO-FindAnyType)

```text
UO.FindAnyType(distance:Any, type:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any, type31:Any) -> Integer
```


### [UO.FindAtCoord](API-UO-FindAtCoord)

```text
UO.FindAtCoord(X:Any, Y:Any) -> Integer
```


### [UO.FindByNotoriety](API-UO-FindByNotoriety)

```text
UO.FindByNotoriety(distance:Any, notoriety:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any) -> Integer
UO.FindByNotoriety(distance:Any, notoriety:Any, notoriety2:Any, notoriety3:Any, notoriety4:Any, notoriety5:Any, notoriety6:Any, notoriety7:Any, notoriety8:Any, notoriety9:Any, notoriety10:Any, notoriety11:Any, notoriety12:Any, notoriety13:Any, notoriety14:Any, notoriety15:Any, notoriety16:Any, notoriety17:Any, notoriety18:Any, notoriety19:Any, notoriety20:Any, notoriety21:Any, notoriety22:Any, notoriety23:Any, notoriety24:Any, notoriety25:Any, notoriety26:Any, notoriety27:Any, notoriety28:Any, notoriety29:Any, notoriety30:Any, notoriety31:Any) -> Integer
```


### [UO.FindCount](API-UO-FindCount)

```text
UO.FindCount() -> Integer
UO.FindCount(id:Any) -> Integer
```


### [UO.FindDistance](API-UO-FindDistance)

```text
UO.FindDistance() -> Integer
UO.FindDistance(value:Any) -> Unit
```


### [UO.FindFullQuantity](API-UO-FindFullQuantity)

```text
UO.FindFullQuantity() -> Any
```


### [UO.FindItem](API-UO-FindItem)

```text
UO.FindItem() -> Any
```


### [UO.FindList](API-UO-FindList)

```text
UO.FindList(list:Any) -> String
UO.FindList(list:Any, container:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, includeIgnored:Any) -> String
```


### [UO.FindMan](API-UO-FindMan)

```text
UO.FindMan() -> Unit
UO.FindMan(notoriety:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any, includeSelf:Any) -> Any
```


### [UO.FindMobile](API-UO-FindMobile)

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionOrKind:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionFilter:Any, kindFilter:Any) -> Integer
```


### [UO.FindNotoriety](API-UO-FindNotoriety)

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```


### [UO.FindQuantity](API-UO-FindQuantity)

```text
UO.FindQuantity() -> Any
```


### [UO.FindType](API-UO-FindType)

```text
UO.FindType(type:Any) -> String
UO.FindType(type:Any, color:Any) -> String
UO.FindType(type:Any, color:Any, container:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, range:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, recursive:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> String
UO.FindType(type:Any, color:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, mobileOnly:Any, itemOnly:Any, includeIgnored:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any, nameMask:Any) -> String
```


### [UO.FindTypeEx](API-UO-FindTypeEx)

```text
UO.FindTypeEx(ObjType:Any, Color:Any, Container:Any, InSub:Any) -> Integer
```


### [UO.FindTypesArrayEx](API-UO-FindTypesArrayEx)

```text
UO.FindTypesArrayEx(ObjTypes:Any, Colors:Any, Containers:Any, InSub:Any) -> Integer
```


### [UO.FindVertical](API-UO-FindVertical)

```text
UO.FindVertical() -> Integer
UO.FindVertical(value:Any) -> Unit
```


### [UO.FireResist](API-UO-FireResist)

```text
UO.FireResist() -> Integer
```


### [UO.FixTalk](API-UO-FixTalk)

```text
UO.FixTalk() -> Unit
```


### [UO.FixWalk](API-UO-FixWalk)

```text
UO.FixWalk() -> Unit
```


### [UO.Flying](API-UO-Flying)

```text
UO.Flying() -> Integer
UO.Flying(id:Any) -> Integer
```


### [UO.Followers](API-UO-Followers)

```text
UO.Followers() -> Integer
```


### [UO.FollowersMax](API-UO-FollowersMax)

```text
UO.FollowersMax() -> Integer
```


### [UO.FontColor](API-UO-FontColor)

```text
UO.FontColor(color:Any) -> Unit
```


### [UO.Forget](API-UO-Forget)

```text
UO.Forget(name:Any) -> Unit
```


### [UO.FoundedParamId](API-UO-FoundedParamId)

```text
UO.FoundedParamId() -> Any
```


### [UO.Frozen](API-UO-Frozen)

```text
UO.Frozen() -> Integer
UO.Frozen(value:Any) -> Integer
```


### [UO.FunRunning](API-UO-FunRunning)

```text
UO.FunRunning(subrutineName:String) -> Integer
```


### [UO.GameServerIPString](API-UO-GameServerIPString)

```text
UO.GameServerIPString() -> Any
```


### [UO.Gate](API-UO-Gate)

```text
UO.Gate() -> Unit
UO.Gate(target:Any) -> Unit
```


### [UO.GetAbilityID](API-UO-GetAbilityID)

```text
UO.GetAbilityID(abilityName:String) -> Integer
```


### [UO.GetAbilityName](API-UO-GetAbilityName)

```text
UO.GetAbilityName(abilityId:Integer) -> String
```


### [UO.GetActiveAbility](API-UO-GetActiveAbility)

```text
UO.GetActiveAbility() -> Any
```


### [UO.GetAlive](API-UO-GetAlive)

```text
UO.GetAlive() -> Integer
UO.GetAlive(value:Any) -> Integer
```


### [UO.GetAltName](API-UO-GetAltName)

```text
UO.GetAltName(ObjID:Any) -> Any
```


### [UO.GetArmor](API-UO-GetArmor)

```text
UO.GetArmor() -> Integer
```


### [UO.GetArrayLength](API-UO-GetArrayLength)

```text
UO.GetArrayLength(arg:Any) -> Any
```


### [UO.GetARStatus](API-UO-GetARStatus)

```text
UO.GetARStatus() -> Any
```


### [UO.GetAutoBuyDelay](API-UO-GetAutoBuyDelay)

```text
UO.GetAutoBuyDelay() -> Any
```


### [UO.GetAutoSellDelay](API-UO-GetAutoSellDelay)

```text
UO.GetAutoSellDelay() -> Any
```


### [UO.GetBuffBarInfo](API-UO-GetBuffBarInfo)

```text
UO.GetBuffBarInfo() -> Any
```


### [UO.GetCharsListForShard](API-UO-GetCharsListForShard)

```text
UO.GetCharsListForShard() -> Any
```


### [UO.GetCliloc](API-UO-GetCliloc)

```text
UO.GetCliloc(ObjID:Any) -> Any
```


### [UO.GetClilocByID](API-UO-GetClilocByID)

```text
UO.GetClilocByID(ClilocID:Any, Params:Any) -> Any
```


### [UO.GetColdResist](API-UO-GetColdResist)

```text
UO.GetColdResist() -> Integer
```


### [UO.GetColor](API-UO-GetColor)

```text
UO.GetColor() -> String
UO.GetColor(id:Any) -> String
```


### [UO.GetContent](API-UO-GetContent)

```text
UO.GetContent(ID:Any) -> Any
```


### [UO.GetContextMenu](API-UO-GetContextMenu)

```text
UO.GetContextMenu() -> Any
```


### [UO.GetDead](API-UO-GetDead)

```text
UO.GetDead() -> Integer
UO.GetDead(value:Any) -> Integer
```


### [UO.GetDex](API-UO-GetDex)

```text
UO.GetDex() -> Integer
UO.GetDex(ObjID:Any) -> Integer
```


### [UO.GetDexterity](API-UO-GetDexterity)

```text
UO.GetDexterity() -> Integer
```


### [UO.GetDir](API-UO-GetDir)

```text
UO.GetDir() -> Integer
UO.GetDir(id:String) -> Integer
UO.GetDir(id:Integer) -> Integer
```


### [UO.GetDirection](API-UO-GetDirection)

```text
UO.GetDirection() -> Integer
UO.GetDirection(ObjID:Any) -> Any
```


### [UO.GetDistance](API-UO-GetDistance)

```text
UO.GetDistance(id:String) -> Integer
UO.GetDistance(id:Integer) -> Integer
UO.GetDistance(ObjID:Any) -> Any
UO.GetDistance(x:Integer, y:Integer) -> Integer
UO.GetDistance(id1:Any, x2:Any, y2:Any) -> Integer
UO.GetDistance(x1:Integer, y1:Integer, x2:Integer, y2:Integer) -> Integer
```


### [UO.GetEasyUO](API-UO-GetEasyUO)

```text
UO.GetEasyUO(number:Any) -> String
```


### [UO.GetEnergyResist](API-UO-GetEnergyResist)

```text
UO.GetEnergyResist() -> Integer
```


### [UO.GetEquipment](API-UO-GetEquipment)

```text
UO.GetEquipment(ID:Any) -> Any
```


### [UO.GetFindedList](API-UO-GetFindedList)

```text
UO.GetFindedList(UserList:Any) -> Any
```


### [UO.GetFireResist](API-UO-GetFireResist)

```text
UO.GetFireResist() -> Integer
```


### [UO.GetFlags](API-UO-GetFlags)

```text
UO.GetFlags(id:Any) -> Integer
```


### [UO.GetFlying](API-UO-GetFlying)

```text
UO.GetFlying() -> Integer
UO.GetFlying(value:Any) -> Integer
```


### [UO.GetFollowers](API-UO-GetFollowers)

```text
UO.GetFollowers() -> Integer
```


### [UO.GetFollowersMax](API-UO-GetFollowersMax)

```text
UO.GetFollowersMax() -> Integer
```


### [UO.GetFoundedText](API-UO-GetFoundedText)

```text
UO.GetFoundedText() -> String
```


### [UO.GetFoundedTextColor](API-UO-GetFoundedTextColor)

```text
UO.GetFoundedTextColor() -> String
```


### [UO.GetFoundedTextID](API-UO-GetFoundedTextID)

```text
UO.GetFoundedTextID() -> Integer
```


### [UO.GetFoundedTextIndex](API-UO-GetFoundedTextIndex)

```text
UO.GetFoundedTextIndex() -> Integer
```


### [UO.GetFoundedTextSerial](API-UO-GetFoundedTextSerial)

```text
UO.GetFoundedTextSerial() -> String
```


### [UO.GetFoundedTextTimer](API-UO-GetFoundedTextTimer)

```text
UO.GetFoundedTextTimer() -> Integer
```


### [UO.GetFoundItems](API-UO-GetFoundItems)

```text
UO.GetFoundItems() -> Any
```


### [UO.GetFrozen](API-UO-GetFrozen)

```text
UO.GetFrozen() -> Integer
UO.GetFrozen(value:Any) -> Integer
```


### [UO.GetGlobal](API-UO-GetGlobal)

```text
UO.GetGlobal(name:String) -> String
UO.GetGlobal(GlobalRegion:Any, VarName:Any) -> Any
```


### [UO.GetGold](API-UO-GetGold)

```text
UO.GetGold() -> Any
```


### [UO.GetGraphic](API-UO-GetGraphic)

```text
UO.GetGraphic() -> String
UO.GetGraphic(id:String) -> String
UO.GetGraphic(id:Integer) -> String
```


### [UO.GetGump](API-UO-GetGump)

```text
UO.GetGump(identifier:String) -> Any
UO.GetGump(identifier:String, key:Integer) -> Any
UO.GetGump(gumpId:Integer, identifier:String) -> Any
UO.GetGump(gumpId:Integer, identifier:String, key:Integer) -> Any
```


### [UO.GetGumpButtonsDescription](API-UO-GetGumpButtonsDescription)

```text
UO.GetGumpButtonsDescription(GumpIndex:Any) -> Array
```


### [UO.GetGumpCount](API-UO-GetGumpCount)

```text
UO.GetGumpCount() -> Integer
```


### [UO.GetGumpFullLines](API-UO-GetGumpFullLines)

```text
UO.GetGumpFullLines(GumpIndex:Any) -> Array
```


### [UO.GetGumpID](API-UO-GetGumpID)

```text
UO.GetGumpID(GumpIndex:Any) -> Integer
```


### [UO.GetGumpInfo](API-UO-GetGumpInfo)

```text
UO.GetGumpInfo(GumpIndex:Any) -> Array
```


### [UO.GetGumpsCount](API-UO-GetGumpsCount)

```text
UO.GetGumpsCount() -> Integer
```


### [UO.GetGumpSerial](API-UO-GetGumpSerial)

```text
UO.GetGumpSerial(GumpIndex:Any) -> Integer
```


### [UO.GetGumpShortLines](API-UO-GetGumpShortLines)

```text
UO.GetGumpShortLines(GumpIndex:Any) -> Array
```


### [UO.GetGumpTextLines](API-UO-GetGumpTextLines)

```text
UO.GetGumpTextLines(GumpIndex:Any) -> Array
```


### [UO.GetHidden](API-UO-GetHidden)

```text
UO.GetHidden() -> Integer
UO.GetHidden(value:Any) -> Integer
```


### [UO.GetHP](API-UO-GetHP)

```text
UO.GetHP() -> Integer
UO.GetHP(id:Integer) -> Integer
UO.GetHP(id:String) -> Integer
UO.GetHP(ObjID:Any) -> Any
```


### [UO.GetIgnoreList](API-UO-GetIgnoreList)

```text
UO.GetIgnoreList() -> Any
```


### [UO.GetInfo](API-UO-GetInfo)

```text
UO.GetInfo(arg:String) -> String
```


### [UO.GetInt](API-UO-GetInt)

```text
UO.GetInt() -> Integer
UO.GetInt(ObjID:Any) -> Integer
```


### [UO.GetIntelligence](API-UO-GetIntelligence)

```text
UO.GetIntelligence() -> Integer
```


### [UO.GetJournal](API-UO-GetJournal)

```text
UO.GetJournal(index:Integer) -> String
```


### [UO.GetJournalColor](API-UO-GetJournalColor)

```text
UO.GetJournalColor(index:Integer) -> String
```


### [UO.GetJournalSerial](API-UO-GetJournalSerial)

```text
UO.GetJournalSerial(index:Integer) -> String
```


### [UO.GetLandscapeTile](API-UO-GetLandscapeTile)

```text
UO.GetLandscapeTile(x:Any, y:Any, map:Any) -> Any
```


### [UO.GetLandTileAt](API-UO-GetLandTileAt)

```text
UO.GetLandTileAt(x:Any, y:Any) -> Any
UO.GetLandTileAt(x:Any, y:Any, map:Any) -> Any
```


### [UO.GetLandTileData](API-UO-GetLandTileData)

```text
UO.GetLandTileData(Tile:Any) -> Any
```


### [UO.GetLandTilesArray](API-UO-GetLandTilesArray)

```text
UO.GetLandTilesArray(Xmin:Any, Ymin:Any, Xmax:Any, Ymax:Any, WorldNum:Any, TileType:Any) -> Any
```


### [UO.GetLandTilesArrayEx](API-UO-GetLandTilesArrayEx)

```text
UO.GetLandTilesArrayEx(Xmin:Any, Ymin:Any, Xmax:Any, Ymax:Any, WorldNum:Any, TileTypes:Any) -> Any
```


### [UO.GetLastMenuItems](API-UO-GetLastMenuItems)

```text
UO.GetLastMenuItems() -> Any
```


### [UO.GetLayer](API-UO-GetLayer)

```text
UO.GetLayer() -> String
UO.GetLayer(id:Any) -> String
```


### [UO.GetLayerCount](API-UO-GetLayerCount)

```text
UO.GetLayerCount(X:Any, Y:Any, WorldNum:Any) -> Any
```


### [UO.GetLife](API-UO-GetLife)

```text
UO.GetLife() -> Integer
```


### [UO.GetLocked](API-UO-GetLocked)

```text
UO.GetLocked(id:Any) -> Integer
```


### [UO.GetLuck](API-UO-GetLuck)

```text
UO.GetLuck() -> Integer
```


### [UO.GetMana](API-UO-GetMana)

```text
UO.GetMana() -> Integer
UO.GetMana(ObjID:Any) -> Any
```


### [UO.GetMapCell](API-UO-GetMapCell)

```text
UO.GetMapCell(X:Any, Y:Any, WorldNum:Any) -> Any
```


### [UO.GetMaxHP](API-UO-GetMaxHP)

```text
UO.GetMaxHP() -> Integer
UO.GetMaxHP(id:Integer) -> Integer
UO.GetMaxHP(id:String) -> Integer
UO.GetMaxHP(ObjID:Any) -> Any
```


### [UO.GetMaxLife](API-UO-GetMaxLife)

```text
UO.GetMaxLife() -> Integer
```


### [UO.GetMaxMana](API-UO-GetMaxMana)

```text
UO.GetMaxMana() -> Integer
UO.GetMaxMana(ObjID:Any) -> Any
```


### [UO.GetMaxStam](API-UO-GetMaxStam)

```text
UO.GetMaxStam() -> Integer
UO.GetMaxStam(ObjID:Any) -> Any
```


### [UO.GetMaxStamina](API-UO-GetMaxStamina)

```text
UO.GetMaxStamina() -> Integer
```


### [UO.GetMaxWeight](API-UO-GetMaxWeight)

```text
UO.GetMaxWeight() -> Integer
```


### [UO.GetMenuItems](API-UO-GetMenuItems)

```text
UO.GetMenuItems(Caption:Any) -> Any
```


### [UO.GetMenuItemsEx](API-UO-GetMenuItemsEx)

```text
UO.GetMenuItemsEx(Caption:Any) -> Any
```


### [UO.GetMobile](API-UO-GetMobile)

```text
UO.GetMobile(ID:Any) -> Any
```


### [UO.GetMobiles](API-UO-GetMobiles)

```text
UO.GetMobiles() -> Any
UO.GetMobiles(distance:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> Any
```


### [UO.GetMultiAllParts](API-UO-GetMultiAllParts)

```text
UO.GetMultiAllParts(MultiID:Any) -> Any
```


### [UO.GetMultiPartsAtPosition](API-UO-GetMultiPartsAtPosition)

```text
UO.GetMultiPartsAtPosition(X:Any, Y:Any) -> Any
```


### [UO.GetMultis](API-UO-GetMultis)

```text
UO.GetMultis() -> Any
```


### [UO.GetName](API-UO-GetName)

```text
UO.GetName() -> String
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
UO.GetName(ObjID:Any) -> Any
```


### [UO.GetNextStepZ](API-UO-GetNextStepZ)

```text
UO.GetNextStepZ(CurrX:Any, CurrY:Any, DestX:Any, DestY:Any, WorldNum:Any, CurrZ:Any) -> Integer
```


### [UO.GetNotoriety](API-UO-GetNotoriety)

```text
UO.GetNotoriety() -> Integer
UO.GetNotoriety(id:Integer) -> Integer
UO.GetNotoriety(id:String) -> Integer
UO.GetNotoriety(ObjID:Any) -> Any
```


### [UO.GetParalisa](API-UO-GetParalisa)

```text
UO.GetParalisa() -> Integer
UO.GetParalisa(value:Any) -> Integer
```


### [UO.GetParalysed](API-UO-GetParalysed)

```text
UO.GetParalysed() -> Integer
UO.GetParalysed(value:Any) -> Integer
```


### [UO.GetParalyzed](API-UO-GetParalyzed)

```text
UO.GetParalyzed() -> Integer
UO.GetParalyzed(value:Any) -> Integer
```


### [UO.GetParent](API-UO-GetParent)

```text
UO.GetParent(ObjID:Any) -> Any
```


### [UO.GetPathArray](API-UO-GetPathArray)

```text
UO.GetPathArray(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any) -> Any
```


### [UO.GetPathArray3D](API-UO-GetPathArray3D)

```text
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any) -> Array
UO.GetPathArray3D(startX:Any, startY:Any, startZ:Any, finishX:Any, finishY:Any, finishZ:Any, map:Any, accuracyXY:Any, accuracyZ:Any, run:Any, maxSteps:Any, maxDistance:Any, avoidMobiles:Any, avoidStatics:Any, allowDoors:Any, allowDiagonal:Any) -> Array
```


### [UO.GetPauseScriptOnDisconnectStatus](API-UO-GetPauseScriptOnDisconnectStatus)

```text
UO.GetPauseScriptOnDisconnectStatus() -> Any
```


### [UO.GetPetsCurrent](API-UO-GetPetsCurrent)

```text
UO.GetPetsCurrent() -> Integer
```


### [UO.GetPetsMax](API-UO-GetPetsMax)

```text
UO.GetPetsMax() -> Integer
```


### [UO.GetPhysicalResist](API-UO-GetPhysicalResist)

```text
UO.GetPhysicalResist() -> Integer
```


### [UO.GetPing](API-UO-GetPing)

```text
UO.GetPing() -> Integer
UO.GetPing(timeout:Any) -> Integer
```


### [UO.GetPlayerStatusText](API-UO-GetPlayerStatusText)

```text
UO.GetPlayerStatusText(ObjID:Any) -> Any
```


### [UO.GetPoisoned](API-UO-GetPoisoned)

```text
UO.GetPoisoned() -> Integer
UO.GetPoisoned(value:Any) -> Integer
```


### [UO.GetPoisonResist](API-UO-GetPoisonResist)

```text
UO.GetPoisonResist() -> Integer
```


### [UO.GetPrice](API-UO-GetPrice)

```text
UO.GetPrice(ObjID:Any) -> Any
```


### [UO.GetProfile](API-UO-GetProfile)

```text
UO.GetProfile(serial:Any) -> String
```


### [UO.GetQuantity](API-UO-GetQuantity)

```text
UO.GetQuantity(id:String) -> Integer
UO.GetQuantity(id:Integer) -> Integer
UO.GetQuantity(ObjID:Any) -> Any
```


### [UO.GetQuestArrow](API-UO-GetQuestArrow)

```text
UO.GetQuestArrow(point:Any) -> Any
```


### [UO.GetRace](API-UO-GetRace)

```text
UO.GetRace() -> Integer
```


### [UO.GetResist](API-UO-GetResist)

```text
UO.GetResist(resistance:Any) -> Integer
```


### [UO.GetResistCold](API-UO-GetResistCold)

```text
UO.GetResistCold() -> Integer
```


### [UO.GetResistEnergy](API-UO-GetResistEnergy)

```text
UO.GetResistEnergy() -> Integer
```


### [UO.GetResistFire](API-UO-GetResistFire)

```text
UO.GetResistFire() -> Integer
```


### [UO.GetResistPhysical](API-UO-GetResistPhysical)

```text
UO.GetResistPhysical() -> Integer
```


### [UO.GetResistPoison](API-UO-GetResistPoison)

```text
UO.GetResistPoison() -> Integer
```


### [UO.GetRun](API-UO-GetRun)

```text
UO.GetRun() -> Integer
UO.GetRun(id:Any) -> Integer
```


### [UO.GetRunMountTimer](API-UO-GetRunMountTimer)

```text
UO.GetRunMountTimer() -> Any
```


### [UO.GetRunUnMountTimer](API-UO-GetRunUnMountTimer)

```text
UO.GetRunUnMountTimer() -> Any
```


### [UO.GetScriptName](API-UO-GetScriptName)

```text
UO.GetScriptName(ScriptIndex:Any) -> String
```


### [UO.GetScriptPath](API-UO-GetScriptPath)

```text
UO.GetScriptPath(ScriptIndex:Any) -> String
```


### [UO.GetScriptsCount](API-UO-GetScriptsCount)

```text
UO.GetScriptsCount() -> Integer
```


### [UO.GetScriptsList](API-UO-GetScriptsList)

```text
UO.GetScriptsList() -> Array
```


### [UO.GetScriptState](API-UO-GetScriptState)

```text
UO.GetScriptState(ScriptIndex:Any) -> Integer
```


### [UO.GetSerial](API-UO-GetSerial)

```text
UO.GetSerial() -> String
UO.GetSerial(id:String) -> String
```


### [UO.GetSex](API-UO-GetSex)

```text
UO.GetSex() -> Integer
```


### [UO.GetShopList](API-UO-GetShopList)

```text
UO.GetShopList() -> Any
```


### [UO.GetSkillCap](API-UO-GetSkillCap)

```text
UO.GetSkillCap(SkillName:Any) -> Decimal
```


### [UO.GetSkillCurrentValue](API-UO-GetSkillCurrentValue)

```text
UO.GetSkillCurrentValue(SkillName:Any) -> Decimal
```


### [UO.GetSkillLockState](API-UO-GetSkillLockState)

```text
UO.GetSkillLockState(SkillName:Any) -> Integer
```


### [UO.GetSkillValue](API-UO-GetSkillValue)

```text
UO.GetSkillValue(SkillName:Any) -> Decimal
```


### [UO.GetStam](API-UO-GetStam)

```text
UO.GetStam() -> Integer
UO.GetStam(ObjID:Any) -> Any
```


### [UO.GetStamina](API-UO-GetStamina)

```text
UO.GetStamina() -> Integer
```


### [UO.GetStaticArt](API-UO-GetStaticArt)

```text
UO.GetStaticArt(ObjType:Any, Hue:Any) -> Any
```


### [UO.GetStaticTileAt](API-UO-GetStaticTileAt)

```text
UO.GetStaticTileAt(x:Any, y:Any, index:Any) -> Any
UO.GetStaticTileAt(x:Any, y:Any, map:Any, index:Any) -> Any
```


### [UO.GetStaticTileData](API-UO-GetStaticTileData)

```text
UO.GetStaticTileData(Tile:Any) -> Any
```


### [UO.GetStaticTiles](API-UO-GetStaticTiles)

```text
UO.GetStaticTiles(x:Any, y:Any, map:Any) -> Any
```


### [UO.GetStaticTilesArray](API-UO-GetStaticTilesArray)

```text
UO.GetStaticTilesArray(Xmin:Any, Ymin:Any, Xmax:Any, Ymax:Any, WorldNum:Any, TileType:Any) -> Any
```


### [UO.GetStaticTilesArrayEx](API-UO-GetStaticTilesArrayEx)

```text
UO.GetStaticTilesArrayEx(Xmin:Any, Ymin:Any, Xmax:Any, Ymax:Any, WorldNum:Any, TileTypes:Any) -> Any
```


### [UO.GetStatLockState](API-UO-GetStatLockState)

```text
UO.GetStatLockState(statNum:Any) -> Integer
```


### [UO.GetStatus](API-UO-GetStatus)

```text
UO.GetStatus(id:String) -> Unit
UO.GetStatus(id:Integer) -> Unit
```


### [UO.GetStr](API-UO-GetStr)

```text
UO.GetStr() -> Integer
UO.GetStr(ObjID:Any) -> Integer
```


### [UO.GetStrength](API-UO-GetStrength)

```text
UO.GetStrength() -> Integer
```


### [UO.GetSurfaceZ](API-UO-GetSurfaceZ)

```text
UO.GetSurfaceZ(X:Any, Y:Any, WorldNum:Any) -> Any
```


### [UO.GetTileFlags](API-UO-GetTileFlags)

```text
UO.GetTileFlags(group:Any, tileId:Any) -> Any
```


### [UO.GetTileHeight](API-UO-GetTileHeight)

```text
UO.GetTileHeight(group:Any, tileId:Any) -> Integer
```


### [UO.GetTileLayer](API-UO-GetTileLayer)

```text
UO.GetTileLayer(group:Any, tileId:Any) -> Integer
```


### [UO.GetTileName](API-UO-GetTileName)

```text
UO.GetTileName(group:Any, tileId:Any) -> String
```


### [UO.GetTileXYM](API-UO-GetTileXYM)

```text
UO.GetTileXYM(x:Any, y:Any, map:Any, tileStart:Any, tileEnd:Any, uoPath:Any) -> Any
```


### [UO.GetTitle](API-UO-GetTitle)

```text
UO.GetTitle(ObjID:Any) -> Any
```


### [UO.GetTooltip](API-UO-GetTooltip)

```text
UO.GetTooltip(ObjID:Any) -> Any
```


### [UO.GetTooltipRec](API-UO-GetTooltipRec)

```text
UO.GetTooltipRec(ObjID:Any) -> Array
```


### [UO.GetTradeContainer](API-UO-GetTradeContainer)

```text
UO.GetTradeContainer(TradeNum:Any, Num:Any) -> Any
```


### [UO.GetTradeOpponent](API-UO-GetTradeOpponent)

```text
UO.GetTradeOpponent(TradeNum:Any) -> Any
```


### [UO.GetTradeOpponentName](API-UO-GetTradeOpponentName)

```text
UO.GetTradeOpponentName(TradeNum:Any) -> Any
```


### [UO.GetType](API-UO-GetType)

```text
UO.GetType(ObjID:Any) -> Any
```


### [UO.GetUserCodepage](API-UO-GetUserCodepage)

```text
UO.GetUserCodepage() -> Integer
```


### [UO.GetUserStatic](API-UO-GetUserStatic)

```text
UO.GetUserStatic(id:Any) -> String
```


### [UO.GetUserStatics](API-UO-GetUserStatics)

```text
UO.GetUserStatics() -> Any
```


### [UO.GetWalkMountTimer](API-UO-GetWalkMountTimer)

```text
UO.GetWalkMountTimer() -> Any
```


### [UO.GetWalkUnmountTimer](API-UO-GetWalkUnmountTimer)

```text
UO.GetWalkUnmountTimer() -> Any
```


### [UO.GetWeaponAbilities](API-UO-GetWeaponAbilities)

```text
UO.GetWeaponAbilities() -> Any
```


### [UO.GetWeight](API-UO-GetWeight)

```text
UO.GetWeight() -> Integer
```


### [UO.GetWord](API-UO-GetWord)

```text
UO.GetWord(value:String, wordIndex:Integer) -> String
UO.GetWord(value:String, wordIndex:Integer, delimiter:String) -> String
```


### [UO.GetWordCount](API-UO-GetWordCount)

```text
UO.GetWordCount(value:String) -> Integer
UO.GetWordCount(value:String, delimiter:String) -> Integer
```


### [UO.GetWorldCell](API-UO-GetWorldCell)

```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```


### [UO.GetWorldItems](API-UO-GetWorldItems)

```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```


### [UO.GetWorldNum](API-UO-GetWorldNum)

```text
UO.GetWorldNum() -> Integer
```


### [UO.GetWorldTilesArray](API-UO-GetWorldTilesArray)

```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```


### [UO.GetX](API-UO-GetX)

```text
UO.GetX() -> Integer
UO.GetX(id:String) -> Integer
UO.GetX(id:Integer) -> Integer
UO.GetX(ObjID:Any) -> Any
```


### [UO.GetY](API-UO-GetY)

```text
UO.GetY() -> Integer
UO.GetY(id:String) -> Integer
UO.GetY(id:Integer) -> Integer
UO.GetY(ObjID:Any) -> Any
```


### [UO.GetYellowBar](API-UO-GetYellowBar)

```text
UO.GetYellowBar(id:Any) -> Integer
```


### [UO.GetZ](API-UO-GetZ)

```text
UO.GetZ() -> Integer
UO.GetZ(id:String) -> Integer
UO.GetZ(id:Integer) -> Integer
UO.GetZ(ObjID:Any) -> Any
```


### [UO.GListClear](API-UO-GListClear)

```text
UO.GListClear() -> Unit
```


### [UO.GListGet](API-UO-GListGet)

```text
UO.GListGet(nameValue:Any) -> Any
```


### [UO.GListPosName](API-UO-GListPosName)

```text
UO.GListPosName(index:Integer) -> String
```


### [UO.GListPosValue](API-UO-GListPosValue)

```text
UO.GListPosValue(index:Integer) -> Any
```


### [UO.GListSet](API-UO-GListSet)

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```


### [UO.GListSize](API-UO-GListSize)

```text
UO.GListSize() -> Integer
```


### [UO.GlobalChatActiveChannel](API-UO-GlobalChatActiveChannel)

```text
UO.GlobalChatActiveChannel() -> Any
```


### [UO.GlobalChatChannelsList](API-UO-GlobalChatChannelsList)

```text
UO.GlobalChatChannelsList() -> Any
```


### [UO.GlobalChatJoinChannel](API-UO-GlobalChatJoinChannel)

```text
UO.GlobalChatJoinChannel(ChName:Any) -> Unit
```


### [UO.GlobalChatLeaveChannel](API-UO-GlobalChatLeaveChannel)

```text
UO.GlobalChatLeaveChannel() -> Unit
```


### [UO.GlobalChatSendMsg](API-UO-GlobalChatSendMsg)

```text
UO.GlobalChatSendMsg(MsgText:Any) -> Unit
```


### [UO.Gold](API-UO-Gold)

```text
UO.Gold() -> Any
```


### [UO.Grab](API-UO-Grab)

```text
UO.Grab() -> Integer
UO.Grab(id:Any) -> Integer
UO.Grab(amount:Integer, id:Integer) -> Integer
UO.Grab(amount:Integer, id:String) -> Integer
UO.Grab(amount:String, id:String) -> Integer
UO.Grab(Count:Any, ObjID:Any) -> Any
UO.Grab(amount:Any, item:Any, container:Any) -> Integer
UO.Grab(amount:Any, item:Any, container:Any, timeout:Any) -> Integer
```


### [UO.Ground](API-UO-Ground)

```text
UO.Ground() -> Integer
```


### [UO.GumpAutoCheckBox](API-UO-GumpAutoCheckBox)

```text
UO.GumpAutoCheckBox(CheckBoxID:Any, Value:Any) -> Unit
```


### [UO.GumpAutoRadiobutton](API-UO-GumpAutoRadiobutton)

```text
UO.GumpAutoRadiobutton(RadiobuttonID:Any, Value:Any) -> Unit
```


### [UO.GumpAutoTextEntry](API-UO-GumpAutoTextEntry)

```text
UO.GumpAutoTextEntry(TextEntryID:Any, Value:Any) -> Unit
```


### [UO.GumpExists](API-UO-GumpExists)

```text
UO.GumpExists(id:Any) -> Integer
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
```


### [UO.GumpObject](API-UO-GumpObject)

```text
UO.GumpObject(gumpId:Any) -> Unit
```


### [UO.Help](API-UO-Help)

```text
UO.Help() -> Unit
```


### [UO.HelpRequest](API-UO-HelpRequest)

```text
UO.HelpRequest() -> Unit
```


### [UO.Hex2Int](API-UO-Hex2Int)

```text
UO.Hex2Int(value:Any) -> Integer
```


### [UO.Hidden](API-UO-Hidden)

```text
UO.Hidden() -> Integer
UO.Hidden(idText:String) -> Integer
UO.Hidden(id:Integer) -> Integer
```


### [UO.Hide](API-UO-Hide)

```text
UO.Hide() -> Unit
UO.Hide(serial:Any) -> Unit
```


### [UO.HighJournal](API-UO-HighJournal)

```text
UO.HighJournal() -> Any
```


### [UO.HP](API-UO-HP)

```text
UO.HP() -> Integer
```


### [UO.HTTP_Body](API-UO-HTTP_Body)

```text
UO.HTTP_Body() -> Any
```


### [UO.HTTP_Get](API-UO-HTTP_Get)

```text
UO.HTTP_Get(URL:Any) -> Unit
UO.HTTP_Get(URL:Any, LStream:Any) -> Unit
```


### [UO.HTTP_Header](API-UO-HTTP_Header)

```text
UO.HTTP_Header() -> Any
```


### [UO.HTTP_Post](API-UO-HTTP_Post)

```text
UO.HTTP_Post(URL:Any, PostData:Any) -> Any
```


### [UO.Ignore](API-UO-Ignore)

```text
UO.Ignore(id:Integer) -> Unit
UO.Ignore(id:String) -> Unit
UO.Ignore(ObjID:Any) -> Unit
UO.Ignore(id:Any, stateValue:Any) -> Unit
```


### [UO.IgnoreOff](API-UO-IgnoreOff)

```text
UO.IgnoreOff(ObjID:Any) -> Unit
```


### [UO.IgnoreReset](API-UO-IgnoreReset)

```text
UO.IgnoreReset() -> Unit
```


### [UO.Info](API-UO-Info)

```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```


### [UO.InfoColor](API-UO-InfoColor)

```text
UO.InfoColor() -> Unit
UO.InfoColor(object:Any) -> Unit
```


### [UO.InfoFindList](API-UO-InfoFindList)

```text
UO.InfoFindList() -> Unit
```


### [UO.InfoGump](API-UO-InfoGump)

```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```


### [UO.InfoGumps](API-UO-InfoGumps)

```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```


### [UO.InfoTile](API-UO-InfoTile)

```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```


### [UO.Inj2EUO](API-UO-Inj2EUO)

```text
UO.Inj2EUO(serialValue:Any) -> String
```


### [UO.InJournal](API-UO-InJournal)

```text
UO.InJournal(pattern:String) -> Integer
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
```


### [UO.InJournalBetweenTimes](API-UO-InJournalBetweenTimes)

```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```


### [UO.InParty](API-UO-InParty)

```text
UO.InParty() -> Integer
```


### [UO.Int](API-UO-Int)

```text
UO.Int() -> Integer
```


### [UO.Int2Hex](API-UO-Int2Hex)

```text
UO.Int2Hex(value:Any) -> String
```


### [UO.Intelligence](API-UO-Intelligence)

```text
UO.Intelligence() -> Integer
```


### [UO.InviteToParty](API-UO-InviteToParty)

```text
UO.InviteToParty(ObjID:Any) -> Unit
```


### [UO.IsActiveSpellAbility](API-UO-IsActiveSpellAbility)

```text
UO.IsActiveSpellAbility(SpellName:Any) -> Any
```


### [UO.IsAlive](API-UO-IsAlive)

```text
UO.IsAlive() -> Integer
UO.IsAlive(value:Any) -> Integer
```


### [UO.IsContainer](API-UO-IsContainer)

```text
UO.IsContainer(ObjID:Any) -> Integer
```


### [UO.IsDead](API-UO-IsDead)

```text
UO.IsDead() -> Integer
UO.IsDead(ObjID:Any) -> Any
```


### [UO.IsFemale](API-UO-IsFemale)

```text
UO.IsFemale(ObjID:Any) -> Integer
```


### [UO.IsFlying](API-UO-IsFlying)

```text
UO.IsFlying() -> Integer
UO.IsFlying(value:Any) -> Integer
```


### [UO.IsFrozen](API-UO-IsFrozen)

```text
UO.IsFrozen() -> Integer
UO.IsFrozen(value:Any) -> Integer
```


### [UO.IsGump](API-UO-IsGump)

```text
UO.IsGump() -> Integer
```


### [UO.IsGumpCanBeClosed](API-UO-IsGumpCanBeClosed)

```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```


### [UO.IsHidden](API-UO-IsHidden)

```text
UO.IsHidden() -> Integer
UO.IsHidden(ObjID:Any) -> Any
```


### [UO.IsHouse](API-UO-IsHouse)

```text
UO.IsHouse(ObjID:Any) -> Integer
```


### [UO.IsMineTile](API-UO-IsMineTile)

```text
UO.IsMineTile(x:Any, y:Any) -> Integer
```


### [UO.IsMovable](API-UO-IsMovable)

```text
UO.IsMovable(ObjID:Any) -> Integer
```


### [UO.IsMoving](API-UO-IsMoving)

```text
UO.IsMoving() -> Integer
```


### [UO.IsNpc](API-UO-IsNpc)

```text
UO.IsNpc() -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
UO.IsNPC(ObjID:Any) -> Integer
```


### [UO.IsObjectExists](API-UO-IsObjectExists)

```text
UO.IsObjectExists(ObjID:Any) -> Integer
```


### [UO.IsOnline](API-UO-IsOnline)

```text
UO.IsOnline() -> Integer
```


### [UO.IsParalysed](API-UO-IsParalysed)

```text
UO.IsParalysed() -> Integer
UO.IsParalysed(value:Any) -> Integer
```


### [UO.IsParalyzed](API-UO-IsParalyzed)

```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```


### [UO.IsPoisoned](API-UO-IsPoisoned)

```text
UO.IsPoisoned() -> Integer
UO.IsPoisoned(ObjID:Any) -> Any
```


### [UO.IsRunning](API-UO-IsRunning)

```text
UO.IsRunning(ObjID:Any) -> Integer
```


### [UO.IsTrade](API-UO-IsTrade)

```text
UO.IsTrade() -> Integer
```


### [UO.IsTreeTile](API-UO-IsTreeTile)

```text
UO.IsTreeTile(x:Any, y:Any) -> Integer
```


### [UO.IsWaitTargetActive](API-UO-IsWaitTargetActive)

```text
UO.IsWaitTargetActive() -> Any
```


### [UO.IsWarMode](API-UO-IsWarMode)

```text
UO.IsWarMode(ObjID:Any) -> Integer
```


### [UO.IsWaterTile](API-UO-IsWaterTile)

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```


### [UO.IsWorldCellPassable](API-UO-IsWorldCellPassable)

```text
UO.IsWorldCellPassable(CurrX:Any, CurrY:Any, CurrZ:Any, DestX:Any, DestY:Any, DestZ:Any, WorldNum:Any) -> Array
```


### [UO.IsYellowHits](API-UO-IsYellowHits)

```text
UO.IsYellowHits(ObjID:Any) -> Integer
```


### [UO.Journal](API-UO-Journal)

```text
UO.Journal(index:Integer) -> String
UO.Journal(StringIndex:Any) -> Any
```


### [UO.JournalColor](API-UO-JournalColor)

```text
UO.JournalColor(index:Integer) -> String
```


### [UO.JournalSerial](API-UO-JournalSerial)

```text
UO.JournalSerial(index:Integer) -> String
```


### [UO.JournalTimer](API-UO-JournalTimer)

```text
UO.JournalTimer(index:Integer) -> Integer
```


### [UO.KeyPress](API-UO-KeyPress)

```text
UO.KeyPress(key:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer, delay:Integer) -> Unit
```


### [UO.LastAttack](API-UO-LastAttack)

```text
UO.LastAttack() -> Any
```


### [UO.LastContainer](API-UO-LastContainer)

```text
UO.LastContainer() -> Any
```


### [UO.LastGump](API-UO-LastGump)

```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```


### [UO.LastJournalMessage](API-UO-LastJournalMessage)

```text
UO.LastJournalMessage() -> Any
```


### [UO.LastMessage](API-UO-LastMessage)

```text
UO.LastMessage() -> String
```


### [UO.LastObject](API-UO-LastObject)

```text
UO.LastObject() -> Any
```


### [UO.LastStatus](API-UO-LastStatus)

```text
UO.LastStatus() -> Integer
```


### [UO.LastStatusX](API-UO-LastStatusX)

```text
UO.LastStatusX() -> Integer
```


### [UO.LastStatusY](API-UO-LastStatusY)

```text
UO.LastStatusY() -> Integer
```


### [UO.LastStepQUsedDoor](API-UO-LastStepQUsedDoor)

```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```


### [UO.LastTarget](API-UO-LastTarget)

```text
UO.LastTarget() -> Integer
```


### [UO.LastTargetX](API-UO-LastTargetX)

```text
UO.LastTargetX() -> Integer
```


### [UO.LastTargetY](API-UO-LastTargetY)

```text
UO.LastTargetY() -> Integer
```


### [UO.LastTile](API-UO-LastTile)

```text
UO.LastTile() -> String
UO.LastTile(index:Any) -> Integer
```


### [UO.Launch](API-UO-Launch)

```text
UO.Launch(file:Any) -> Integer
UO.Launch(file:Any, parameters:Any) -> Integer
UO.Launch(file:Any, parameters:Any, workingDirectory:Any) -> Integer
UO.Launch(file:Any, parameters:Any, workingDirectory:Any, hidden:Any) -> Integer
```


### [UO.LClick](API-UO-LClick)

```text
UO.LClick(x:Integer, y:Integer) -> Unit
```


### [UO.LDblClick](API-UO-LDblClick)

```text
UO.LDblClick(x:Integer, y:Integer) -> Unit
```


### [UO.Life](API-UO-Life)

```text
UO.Life() -> Any
```


### [UO.Light](API-UO-Light)

```text
UO.Light() -> Unit
UO.Light(value:Any) -> Unit
```


### [UO.LineCount](API-UO-LineCount)

```text
UO.LineCount() -> Any
```


### [UO.LineID](API-UO-LineID)

```text
UO.LineID() -> Any
```


### [UO.LineIndex](API-UO-LineIndex)

```text
UO.LineIndex() -> Any
```


### [UO.LineMsgType](API-UO-LineMsgType)

```text
UO.LineMsgType() -> Any
```


### [UO.LineName](API-UO-LineName)

```text
UO.LineName() -> Any
```


### [UO.LineTextColor](API-UO-LineTextColor)

```text
UO.LineTextColor() -> Any
```


### [UO.LineTextFont](API-UO-LineTextFont)

```text
UO.LineTextFont() -> Any
```


### [UO.LineTime](API-UO-LineTime)

```text
UO.LineTime() -> Any
```


### [UO.LineType](API-UO-LineType)

```text
UO.LineType() -> Any
```


### [UO.LoadHotkeys](API-UO-LoadHotkeys)

```text
UO.LoadHotkeys() -> Unit
```


### [UO.LOSOptions](API-UO-LOSOptions)

```text
UO.LOSOptions() -> Any
UO.LOSOptions(value:Any) -> Any
```


### [UO.LowJournal](API-UO-LowJournal)

```text
UO.LowJournal() -> Any
```


### [UO.Luck](API-UO-Luck)

```text
UO.Luck() -> Integer
```


### [UO.MakeFakeItem](API-UO-MakeFakeItem)

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```


### [UO.Mana](API-UO-Mana)

```text
UO.Mana() -> Any
```


### [UO.MassMove](API-UO-MassMove)

```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```


### [UO.MassPriceMove](API-UO-MassPriceMove)

```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```


### [UO.MaxHP](API-UO-MaxHP)

```text
UO.MaxHP() -> Integer
```


### [UO.MaxLife](API-UO-MaxLife)

```text
UO.MaxLife() -> Any
```


### [UO.MaxMana](API-UO-MaxMana)

```text
UO.MaxMana() -> Any
```


### [UO.MaxStam](API-UO-MaxStam)

```text
UO.MaxStam() -> Any
```


### [UO.MaxStamina](API-UO-MaxStamina)

```text
UO.MaxStamina() -> Integer
```


### [UO.MaxWeight](API-UO-MaxWeight)

```text
UO.MaxWeight() -> Integer
```


### [UO.MenuHookPresent](API-UO-MenuHookPresent)

```text
UO.MenuHookPresent() -> Any
```


### [UO.MenuPresent](API-UO-MenuPresent)

```text
UO.MenuPresent() -> Any
```


### [UO.MFGI](API-UO-MFGI)

```text
UO.MFGI() -> Unit
```


### [UO.MobileCanBeRenamed](API-UO-MobileCanBeRenamed)

```text
UO.MobileCanBeRenamed(MobID:Any) -> Integer
```


### [UO.Morph](API-UO-Morph)

```text
UO.Morph(type:String) -> Unit
UO.Morph(type:Integer) -> Unit
```


### [UO.Mount](API-UO-Mount)

```text
UO.Mount() -> Unit
UO.Mount(mount:Any) -> Unit
```


### [UO.Move](API-UO-Move)

```text
UO.Move() -> Integer
```


### [UO.moveBetweenTwoCorners](API-UO-moveBetweenTwoCorners)

```text
UO.moveBetweenTwoCorners() -> Any
UO.moveBetweenTwoCorners(value:Any) -> Any
```


### [UO.MoveBoat](API-UO-MoveBoat)

```text
UO.MoveBoat(Direction:Any, Speed:Any) -> Unit
```


### [UO.moveCheckStamina](API-UO-moveCheckStamina)

```text
UO.moveCheckStamina() -> Any
UO.moveCheckStamina(value:Any) -> Any
```


### [UO.moveExitOnDisconnect](API-UO-moveExitOnDisconnect)

```text
UO.moveExitOnDisconnect() -> Any
UO.moveExitOnDisconnect(value:Any) -> Any
```


### [UO.moveHeuristicMult](API-UO-moveHeuristicMult)

```text
UO.moveHeuristicMult() -> Any
UO.moveHeuristicMult(value:Any) -> Any
```


### [UO.MoveItem](API-UO-MoveItem)

```text
UO.MoveItem(id:Any) -> Integer
UO.MoveItem(id:Any, amount:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any) -> Integer
UO.MoveItem(id:Any, amount:Any, targetContainer:Any, x:Any, y:Any, z:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any) -> Integer
UO.MoveItem(item:Any, amount:Any, container:Any, x:Any, y:Any, z:Any, timeout:Any, waitConfirmation:Any) -> Integer
```


### [UO.MoveItems](API-UO-MoveItems)

```text
UO.MoveItems(Container:Any, ItemsType:Any, ItemsColor:Any, MoveIntoID:Any, X:Any, Y:Any, Z:Any, DelayMS:Any) -> Any
```


### [UO.MoveOff](API-UO-MoveOff)

```text
UO.MoveOff() -> Unit
```


### [UO.MoveOn](API-UO-MoveOn)

```text
UO.MoveOn() -> Unit
```


### [UO.moveOpenDoor](API-UO-moveOpenDoor)

```text
UO.moveOpenDoor() -> Any
UO.moveOpenDoor(value:Any) -> Any
```


### [UO.MoverStop](API-UO-MoverStop)

```text
UO.MoverStop() -> Unit
```


### [UO.moveThroughCorner](API-UO-moveThroughCorner)

```text
UO.moveThroughCorner() -> Any
UO.moveThroughCorner(value:Any) -> Any
```


### [UO.moveThroughNPC](API-UO-moveThroughNPC)

```text
UO.moveThroughNPC() -> Any
UO.moveThroughNPC(value:Any) -> Any
```


### [UO.moveTurnCost](API-UO-moveTurnCost)

```text
UO.moveTurnCost() -> Any
UO.moveTurnCost(value:Any) -> Any
```


### [UO.MoveXY](API-UO-MoveXY)

```text
UO.MoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Any
```


### [UO.MoveXYZ](API-UO-MoveXYZ)

```text
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any) -> Integer
UO.MoveXYZ(x:Any, y:Any, z:Any, accuracyXY:Any, accuracyZ:Any, running:Any, timeout:Any, maxSteps:Any, avoidMobiles:Any, openDoors:Any) -> Integer
```


### [UO.Moving](API-UO-Moving)

```text
UO.Moving() -> Integer
```


### [UO.Msg](API-UO-Msg)

```text
UO.Msg(message:String) -> Unit
```


### [UO.Name](API-UO-Name)

```text
UO.Name() -> String
```


### [UO.NewMoveXY](API-UO-NewMoveXY)

```text
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any, stopOnStuck:Any) -> Integer
```


### [UO.Notoriety](API-UO-Notoriety)

```text
UO.Notoriety() -> Integer
```


### [UO.NumGumpButton](API-UO-NumGumpButton)

```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```


### [UO.NumGumpCheckBox](API-UO-NumGumpCheckBox)

```text
UO.NumGumpCheckBox(GumpIndex:Any, CBID:Any, Value:Any) -> Integer
```


### [UO.NumGumpRadiobutton](API-UO-NumGumpRadiobutton)

```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```


### [UO.NumGumpTextEntry](API-UO-NumGumpTextEntry)

```text
UO.NumGumpTextEntry(GumpIndex:Any, TextEntryID:Any, Value:Any) -> Integer
```


### [UO.ObjAtLayer](API-UO-ObjAtLayer)

```text
UO.ObjAtLayer(layer:String) -> Any
UO.ObjAtLayer(LayerType:Any) -> Integer
```


### [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx)

```text
UO.ObjAtLayerEx(LayerType:Any, PlayerID:Any) -> Integer
```


### [UO.Online](API-UO-Online)

```text
UO.Online() -> Integer
```


### [UO.OpenContainer](API-UO-OpenContainer)

```text
UO.OpenContainer(id:Any) -> Unit
UO.OpenContainer(id:Any, timeout:Any) -> Unit
```


### [UO.OpenDoor](API-UO-OpenDoor)

```text
UO.OpenDoor() -> Unit
```


### [UO.OpenIDE](API-UO-OpenIDE)

```text
UO.OpenIDE() -> Unit
UO.OpenIDE(filePath:Any) -> Unit
```


### [UO.Paralyzed](API-UO-Paralyzed)

```text
UO.Paralyzed() -> Integer
UO.Paralyzed(value:Any) -> Integer
```


### [UO.PartyAcceptInvite](API-UO-PartyAcceptInvite)

```text
UO.PartyAcceptInvite() -> Unit
```


### [UO.PartyCanLootMe](API-UO-PartyCanLootMe)

```text
UO.PartyCanLootMe(Value:Any) -> Unit
```


### [UO.PartyDeclineInvite](API-UO-PartyDeclineInvite)

```text
UO.PartyDeclineInvite() -> Unit
```


### [UO.PartyLeave](API-UO-PartyLeave)

```text
UO.PartyLeave() -> Unit
```


### [UO.PartyMembersList](API-UO-PartyMembersList)

```text
UO.PartyMembersList() -> Any
```


### [UO.PartyPrivateMessageTo](API-UO-PartyPrivateMessageTo)

```text
UO.PartyPrivateMessageTo(ObjID:Any, Msg:Any) -> Unit
```


### [UO.PartySay](API-UO-PartySay)

```text
UO.PartySay(Msg:Any) -> Unit
```


### [UO.PauseResumeScript](API-UO-PauseResumeScript)

```text
UO.PauseResumeScript(ScriptIndex:Any) -> Unit
```


### [UO.PetsCurrent](API-UO-PetsCurrent)

```text
UO.PetsCurrent() -> Integer
```


### [UO.PetsMax](API-UO-PetsMax)

```text
UO.PetsMax() -> Integer
```


### [UO.PhysicalResist](API-UO-PhysicalResist)

```text
UO.PhysicalResist() -> Integer
```


### [UO.Picking](API-UO-Picking)

```text
UO.Picking() -> Integer
```


### [UO.PlayWav](API-UO-PlayWav)

```text
UO.PlayWav(file:String) -> Integer
UO.PlayWav(FileName:Any) -> Any
```


### [UO.PMove](API-UO-PMove)

```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```


### [UO.Poison](API-UO-Poison)

```text
UO.Poison() -> Unit
UO.Poison(target:Any) -> Unit
```


### [UO.Poisoned](API-UO-Poisoned)

```text
UO.Poisoned() -> Integer
UO.Poisoned(id:Any) -> Integer
```


### [UO.PoisonResist](API-UO-PoisonResist)

```text
UO.PoisonResist() -> Integer
```


### [UO.PredictedDirection](API-UO-PredictedDirection)

```text
UO.PredictedDirection() -> Integer
```


### [UO.PredictedX](API-UO-PredictedX)

```text
UO.PredictedX() -> Integer
```


### [UO.PredictedY](API-UO-PredictedY)

```text
UO.PredictedY() -> Integer
```


### [UO.PredictedZ](API-UO-PredictedZ)

```text
UO.PredictedZ() -> Integer
```


### [UO.Press](API-UO-Press)

```text
UO.Press(key:Integer) -> Unit
UO.Press(key:Integer, count:Integer) -> Unit
UO.Press(key:Integer, count:Integer, delay:Integer) -> Unit
```


### [UO.Print](API-UO-Print)

```text
UO.Print(msg:Any) -> Unit
UO.Print(msg:Any, color:Any) -> Unit
```


### [UO.PrivateGetTile](API-UO-PrivateGetTile)

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```


### [UO.ProfileName](API-UO-ProfileName)

```text
UO.ProfileName() -> Any
```


### [UO.ProfileShardName](API-UO-ProfileShardName)

```text
UO.ProfileShardName() -> Any
```


### [UO.ProxyIP](API-UO-ProxyIP)

```text
UO.ProxyIP() -> Any
```


### [UO.ProxyPort](API-UO-ProxyPort)

```text
UO.ProxyPort() -> Any
```


### [UO.QuestRequest](API-UO-QuestRequest)

```text
UO.QuestRequest() -> Unit
```


### [UO.Race](API-UO-Race)

```text
UO.Race() -> Any
```


### [UO.Random](API-UO-Random)

```text
UO.Random(max:Integer) -> Integer
UO.Random(min:Integer, max:Integer) -> Integer
```


### [UO.RClick](API-UO-RClick)

```text
UO.RClick(x:Integer, y:Integer) -> Unit
```


### [UO.RDblClick](API-UO-RDblClick)

```text
UO.RDblClick(x:Integer, y:Integer) -> Unit
```


### [UO.ReadStaticsXY](API-UO-ReadStaticsXY)

```text
UO.ReadStaticsXY(X:Any, Y:Any, WorldNum:Any) -> Any
```


### [UO.Recall](API-UO-Recall)

```text
UO.Recall() -> Unit
UO.Recall(target:Any) -> Unit
```


### [UO.ReceiveObjectName](API-UO-ReceiveObjectName)

```text
UO.ReceiveObjectName(id:Any) -> Unit
UO.ReceiveObjectName(id:Any, timeout:Any) -> Unit
```


### [UO.RemoveEarrings](API-UO-RemoveEarrings)

```text
UO.RemoveEarrings() -> Unit
```


### [UO.RemoveFigure](API-UO-RemoveFigure)

```text
UO.RemoveFigure(FigureID:Any) -> Any
```


### [UO.RemoveFromParty](API-UO-RemoveFromParty)

```text
UO.RemoveFromParty(ObjID:Any) -> Unit
```


### [UO.RemoveHat](API-UO-RemoveHat)

```text
UO.RemoveHat() -> Unit
```


### [UO.RemoveNeckless](API-UO-RemoveNeckless)

```text
UO.RemoveNeckless() -> Unit
```


### [UO.RemoveRing](API-UO-RemoveRing)

```text
UO.RemoveRing() -> Unit
```


### [UO.RemoveUserStatic](API-UO-RemoveUserStatic)

```text
UO.RemoveUserStatic(ID:Any) -> Any
```


### [UO.Rename](API-UO-Rename)

```text
UO.Rename(mobile:Any, newName:Any) -> Unit
```


### [UO.RenameMobile](API-UO-RenameMobile)

```text
UO.RenameMobile(MobID:Any, NewName:Any) -> Unit
```


### [UO.ReqProfile](API-UO-ReqProfile)

```text
UO.ReqProfile() -> Unit
UO.ReqProfile(mobile:Any) -> Unit
```


### [UO.RequestContextMenu](API-UO-RequestContextMenu)

```text
UO.RequestContextMenu(ObjID:Any) -> Unit
```


### [UO.RequestStats](API-UO-RequestStats)

```text
UO.RequestStats(ObjID:Any) -> Unit
```


### [UO.ReqVirtuesGump](API-UO-ReqVirtuesGump)

```text
UO.ReqVirtuesGump() -> Unit
```


### [UO.Resend](API-UO-Resend)

```text
UO.Resend() -> Unit
```


### [UO.ResetProfile](API-UO-ResetProfile)

```text
UO.ResetProfile() -> Unit
```


### [UO.ResistCold](API-UO-ResistCold)

```text
UO.ResistCold() -> Integer
```


### [UO.ResistEnergy](API-UO-ResistEnergy)

```text
UO.ResistEnergy() -> Integer
```


### [UO.ResistFire](API-UO-ResistFire)

```text
UO.ResistFire() -> Integer
```


### [UO.ResistPhysical](API-UO-ResistPhysical)

```text
UO.ResistPhysical() -> Integer
```


### [UO.ResistPoison](API-UO-ResistPoison)

```text
UO.ResistPoison() -> Integer
```


### [UO.Salute](API-UO-Salute)

```text
UO.Salute() -> Unit
```


### [UO.SaveConfig](API-UO-SaveConfig)

```text
UO.SaveConfig() -> Unit
```


### [UO.SaveHotkeys](API-UO-SaveHotkeys)

```text
UO.SaveHotkeys() -> Unit
```


### [UO.Say](API-UO-Say)

```text
UO.Say(message:String) -> Unit
```


### [UO.SayU](API-UO-SayU)

```text
UO.SayU(text:Any) -> Unit
```


### [UO.ScanInt](API-UO-ScanInt)

```text
UO.ScanInt(textValue:Any, startValue:Any) -> Integer
```


### [UO.SelectGump](API-UO-SelectGump)

```text
UO.SelectGump(id:Any) -> Unit
```


### [UO.SelectIgnoreList](API-UO-SelectIgnoreList)

```text
UO.SelectIgnoreList(list:Any) -> Unit
```


### [UO.Self](API-UO-Self)

```text
UO.Self() -> Integer
```


### [UO.Sell](API-UO-Sell)

```text
UO.Sell(type:Any) -> Unit
UO.Sell(type:Any, color:Any) -> Unit
UO.Sell(type:Any, color:Any, quantity:Any) -> Unit
```


### [UO.SendGumpSelect](API-UO-SendGumpSelect)

```text
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
```


### [UO.SendShopReply](API-UO-SendShopReply)

```text
UO.SendShopReply(reply:Any) -> Unit
```


### [UO.ServerPrint](API-UO-ServerPrint)

```text
UO.ServerPrint(message:String) -> Unit
```


### [UO.Set](API-UO-Set)

```text
UO.Set(name:String, valueStr:String) -> Unit
UO.Set(name:String, value:Integer) -> Unit
```


### [UO.SetARExtParams](API-UO-SetARExtParams)

```text
UO.SetARExtParams() -> Unit
UO.SetARExtParams(ShardName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any, UseAtEveryConnect:Any) -> Unit
```


### [UO.SetArm](API-UO-SetArm)

```text
UO.SetArm(name:String) -> Unit
```


### [UO.SetARStatus](API-UO-SetARStatus)

```text
UO.SetARStatus(Value:Any) -> Unit
```


### [UO.SetAutoBuyDelay](API-UO-SetAutoBuyDelay)

```text
UO.SetAutoBuyDelay(Value:Any) -> Unit
```


### [UO.SetAutoSellDelay](API-UO-SetAutoSellDelay)

```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```


### [UO.SetBadLocation](API-UO-SetBadLocation)

```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```


### [UO.SetBadObject](API-UO-SetBadObject)

```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```


### [UO.SetCatchBag](API-UO-SetCatchBag)

```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```


### [UO.SetContextMenuHook](API-UO-SetContextMenuHook)

```text
UO.SetContextMenuHook(MenuID:Any, EntryNumber:Any) -> Unit
```


### [UO.SetDefault](API-UO-SetDefault)

```text
UO.SetDefault(name:Any, object:Any) -> Unit
```


### [UO.SetDress](API-UO-SetDress)

```text
UO.SetDress() -> Unit
UO.SetDress(name:String) -> Unit
```


### [UO.SetDressSpeed](API-UO-SetDressSpeed)

```text
UO.SetDressSpeed(delayms:Integer) -> Unit
```


### [UO.SetEasyUO](API-UO-SetEasyUO)

```text
UO.SetEasyUO(number:Any, value:Any) -> Unit
```


### [UO.SetEvent](API-UO-SetEvent)

```text
UO.SetEvent(name:Any, stateValue:Any) -> Unit
UO.SetEvent(name:Any, stateValue:Any, repeatOrHandler:Any) -> Unit
UO.SetEvent(nameValue:Any, stateValue:Any, repeatValue:Any, subNameValue:Any) -> Unit
```


### [UO.SetEventProc](API-UO-SetEventProc)

```text
UO.SetEventProc(Eventname:Any, Procname:Any) -> Unit
```


### [UO.SetGlobal](API-UO-SetGlobal)

```text
UO.SetGlobal(name:String, value:String) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Unit
```


### [UO.SetGump](API-UO-SetGump)

```text
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
```


### [UO.SetJournalLine](API-UO-SetJournalLine)

```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
```


### [UO.SetMulPath](API-UO-SetMulPath)

```text
UO.SetMulPath(pathValue:Any) -> Unit
```


### [UO.SetPauseScriptOnDisconnectStatus](API-UO-SetPauseScriptOnDisconnectStatus)

```text
UO.SetPauseScriptOnDisconnectStatus(Value:Any) -> Unit
```


### [UO.SetRec](API-UO-SetRec)

```text
UO.SetRec() -> Unit
```


### [UO.SetReceivingContainer](API-UO-SetReceivingContainer)

```text
UO.SetReceivingContainer() -> Unit
UO.SetReceivingContainer(id:Integer) -> Unit
UO.SetReceivingContainer(id:String) -> Unit
```


### [UO.SetRunMountTimer](API-UO-SetRunMountTimer)

```text
UO.SetRunMountTimer(Value:Any) -> Unit
```


### [UO.SetRunUnmountTimer](API-UO-SetRunUnmountTimer)

```text
UO.SetRunUnmountTimer(Value:Any) -> Unit
```


### [UO.SetScriptName](API-UO-SetScriptName)

```text
UO.SetScriptName(ScriptIndex:Any, Value:Any) -> Unit
```


### [UO.SetSeason](API-UO-SetSeason)

```text
UO.SetSeason(season:Any) -> Unit
```


### [UO.SetShowZ](API-UO-SetShowZ)

```text
UO.SetShowZ(stateValue:Any) -> Unit
```


### [UO.SetSilentMode](API-UO-SetSilentMode)

```text
UO.SetSilentMode(Value:Any) -> Unit
```


### [UO.SetSkillLockState](API-UO-SetSkillLockState)

```text
UO.SetSkillLockState(SkillName:Any, skillState:Any) -> Unit
```


### [UO.SetStatLockState](API-UO-SetStatLockState)

```text
UO.SetStatLockState(statNum:Any, statState:Any) -> Unit
```


### [UO.SetStatState](API-UO-SetStatState)

```text
UO.SetStatState(statNum:Any, statState:Any) -> Unit
```


### [UO.SetWalkMountTimer](API-UO-SetWalkMountTimer)

```text
UO.SetWalkMountTimer(Value:Any) -> Unit
```


### [UO.SetWalkUnmountTimer](API-UO-SetWalkUnmountTimer)

```text
UO.SetWalkUnmountTimer(Value:Any) -> Unit
```


### [UO.SetWarMode](API-UO-SetWarMode)

```text
UO.SetWarMode(Value:Any) -> Unit
```


### [UO.Sex](API-UO-Sex)

```text
UO.Sex() -> Any
```


### [UO.ShardName](API-UO-ShardName)

```text
UO.ShardName() -> Any
```


### [UO.ShardPath](API-UO-ShardPath)

```text
UO.ShardPath() -> Any
```


### [UO.Shop](API-UO-Shop)

```text
UO.Shop() -> Unit
```


### [UO.ShowJournal](API-UO-ShowJournal)

```text
UO.ShowJournal() -> Unit
```


### [UO.ShutdownWindows](API-UO-ShutdownWindows)

```text
UO.ShutdownWindows(state:Any) -> Unit
```


### [UO.SkillLockState](API-UO-SkillLockState)

```text
UO.SkillLockState(SkillName:Any, skillState:Any) -> Unit
```


### [UO.SkillVal](API-UO-SkillVal)

```text
UO.SkillVal(skillName:String) -> Integer
UO.SkillVal(skill:Any, variant:Any) -> Integer
```


### [UO.Snap](API-UO-Snap)

```text
UO.Snap() -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
```


### [UO.Snoop](API-UO-Snoop)

```text
UO.Snoop() -> Unit
UO.Snoop(container:Any) -> Unit
```


### [UO.Sound](API-UO-Sound)

```text
UO.Sound(soundId:Any) -> Unit
```


### [UO.Specmove](API-UO-Specmove)

```text
UO.Specmove(direction:Any) -> Unit
UO.Specmove(direction:Any, running:Any) -> Unit
```


### [UO.Stam](API-UO-Stam)

```text
UO.Stam() -> Any
```


### [UO.Stamina](API-UO-Stamina)

```text
UO.Stamina() -> Integer
```


### [UO.StartScript](API-UO-StartScript)

```text
UO.StartScript(ScriptPath:Any) -> Integer
```


### [UO.StealthCnt](API-UO-StealthCnt)

```text
UO.StealthCnt() -> Integer
```


### [UO.ClientInfo](API-UO-ClientInfo)

```text
UO.ClientInfo() -> Array
```


### [UO.ClientPath](API-UO-ClientPath)

```text
UO.ClientPath() -> String
```


### [UO.ClientProfilePath](API-UO-ClientProfilePath)

```text
UO.ClientProfilePath() -> String
```


### [UO.Step](API-UO-Step)

```text
UO.Step(Direction:Any, Running:Any) -> Any
```


### [UO.StepQ](API-UO-StepQ)

```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```


### [UO.StopAllScripts](API-UO-StopAllScripts)

```text
UO.StopAllScripts() -> Unit
```


### [UO.StopBoat](API-UO-StopBoat)

```text
UO.StopBoat() -> Unit
```


### [UO.StopScript](API-UO-StopScript)

```text
UO.StopScript(ScriptIndex:Any) -> Unit
```


### [UO.Str](API-UO-Str)

```text
UO.Str() -> Integer
```


### [UO.Strength](API-UO-Strength)

```text
UO.Strength() -> Integer
```


### [UO.SubExists](API-UO-SubExists)

```text
UO.SubExists(subrutineName:String) -> Integer
```


### [UO.Target](API-UO-Target)

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```


### [UO.TargetByResource](API-UO-TargetByResource)

```text
UO.TargetByResource(ObjID:Any, Resource:Any) -> Unit
```


### [UO.TargetID](API-UO-TargetID)

```text
UO.TargetID() -> Any
```


### [UO.Targeting](API-UO-Targeting)

```text
UO.Targeting() -> Integer
```


### [UO.TargetPresent](API-UO-TargetPresent)

```text
UO.TargetPresent() -> Any
```


### [UO.TargetToObject](API-UO-TargetToObject)

```text
UO.TargetToObject(ObjID:Any) -> Unit
```


### [UO.TargetToTile](API-UO-TargetToTile)

```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```


### [UO.TargetToXYZ](API-UO-TargetToXYZ)

```text
UO.TargetToXYZ(X:Any, Y:Any, Z:Any) -> Unit
```


### [UO.Terminate](API-UO-Terminate)

```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```


### [UO.TerminateAll](API-UO-TerminateAll)

```text
UO.TerminateAll() -> Unit
```


### [UO.TextClear](API-UO-TextClear)

```text
UO.TextClear() -> Unit
```


### [UO.TextClose](API-UO-TextClose)

```text
UO.TextClose() -> Unit
```


### [UO.TextOpen](API-UO-TextOpen)

```text
UO.TextOpen() -> Unit
```


### [UO.TextPrint](API-UO-TextPrint)

```text
UO.TextPrint(text:String) -> Unit
```


### [UO.TicksAnim](API-UO-TicksAnim)

```text
UO.TicksAnim() -> Integer
```


### [UO.TicksDead](API-UO-TicksDead)

```text
UO.TicksDead() -> Integer
```


### [UO.TicksSkill](API-UO-TicksSkill)

```text
UO.TicksSkill() -> Integer
```


### [UO.TicksSpell](API-UO-TicksSpell)

```text
UO.TicksSpell() -> Integer
```


### [UO.TicksTarget](API-UO-TicksTarget)

```text
UO.TicksTarget() -> Integer
```


### [UO.TicksUse](API-UO-TicksUse)

```text
UO.TicksUse() -> Integer
```


### [UO.Time](API-UO-Time)

```text
UO.Time() -> Integer
```


### [UO.Timer](API-UO-Timer)

```text
UO.Timer() -> Integer
```


### [UO.ToggleFly](API-UO-ToggleFly)

```text
UO.ToggleFly() -> Unit
```


### [UO.Track](API-UO-Track)

```text
UO.Track() -> Unit
UO.Track(flag:Any) -> Unit
UO.Track(flagRaw:Any, x:Any, y:Any) -> Unit
```


### [UO.TradeCheck](API-UO-TradeCheck)

```text
UO.TradeCheck(windowIndex:Any) -> Integer
UO.TradeCheck(TradeNum:Any, Num:Any) -> Any
UO.TradeCheck(windowIndex:Any, checkbox:Any, stateValue:Any) -> Integer
```


### [UO.TradeContainer](API-UO-TradeContainer)

```text
UO.TradeContainer(windowIndex:Any) -> String
```


### [UO.TradeCount](API-UO-TradeCount)

```text
UO.TradeCount() -> Integer
```


### [UO.TradeName](API-UO-TradeName)

```text
UO.TradeName(windowIndex:Any) -> String
```


### [UO.TradeOpponent](API-UO-TradeOpponent)

```text
UO.TradeOpponent(windowIndex:Any) -> String
```


### [UO.Undress](API-UO-Undress)

```text
UO.Undress() -> Integer
```


### [UO.Unequip](API-UO-Unequip)

```text
UO.Unequip(layer:String) -> Integer
UO.Unequip(Layer:Any) -> Any
```


### [UO.UnequipItems](API-UO-UnequipItems)

```text
UO.UnequipItems(Items:Any) -> Any
```


### [UO.UnsetArm](API-UO-UnsetArm)

```text
UO.UnsetArm(name:String) -> Unit
```


### [UO.UnsetCatchBag](API-UO-UnsetCatchBag)

```text
UO.UnsetCatchBag() -> Unit
```


### [UO.UnsetDress](API-UO-UnsetDress)

```text
UO.UnsetDress(name:String) -> Unit
```


### [UO.UnsetReceivingContainer](API-UO-UnsetReceivingContainer)

```text
UO.UnsetReceivingContainer() -> Unit
```


### [UO.UOAMessage](API-UO-UOAMessage)

```text
UO.UOAMessage(text:Any) -> Unit
```


### [UO.UOSay](API-UO-UOSay)

```text
UO.UOSay(Text:Any) -> Unit
```


### [UO.UOSayColor](API-UO-UOSayColor)

```text
UO.UOSayColor(Text:Any, Color:Any) -> Unit
```


### [UO.UpdateFigure](API-UO-UpdateFigure)

```text
UO.UpdateFigure(FigureID:Any, figure:Any) -> Any
```


### [UO.UpdateObject](API-UO-UpdateObject)

```text
UO.UpdateObject(id:Any) -> Unit
```


### [UO.UseAbility](API-UO-UseAbility)

```text
UO.UseAbility(abilityName:String) -> Integer
UO.UseAbility(abilityId:Integer) -> Integer
```


### [UO.UseFromGround](API-UO-UseFromGround)

```text
UO.UseFromGround(type:Any) -> Integer
UO.UseFromGround(type:Any, color:Any) -> Integer
```


### [UO.UseItemOnMobile](API-UO-UseItemOnMobile)

```text
UO.UseItemOnMobile(ItemSerial:Any, TargetSerial:Any) -> Unit
```


### [UO.UseObject](API-UO-UseObject)

```text
UO.UseObject(id:String) -> Unit
UO.UseObject(id:Integer) -> Unit
UO.UseObject(ObjID:Any) -> Unit
```


### [UO.UseOtherPaperdollScroll](API-UO-UseOtherPaperdollScroll)

```text
UO.UseOtherPaperdollScroll(ObjID:Any) -> Unit
```


### [UO.UsePrimaryAbility](API-UO-UsePrimaryAbility)

```text
UO.UsePrimaryAbility() -> Unit
```


### [UO.UseProxy](API-UO-UseProxy)

```text
UO.UseProxy() -> Any
```


### [UO.UseRec](API-UO-UseRec)

```text
UO.UseRec() -> Unit
```


### [UO.UserObject](API-UO-UserObject)

```text
UO.UserObject(serialOrName:Any) -> Unit
```


### [UO.UserStaticExists](API-UO-UserStaticExists)

```text
UO.UserStaticExists(id:Any) -> Integer
```


### [UO.UseSecondaryAbility](API-UO-UseSecondaryAbility)

```text
UO.UseSecondaryAbility() -> Unit
```


### [UO.UseSelfPaperdollScroll](API-UO-UseSelfPaperdollScroll)

```text
UO.UseSelfPaperdollScroll() -> Unit
```


### [UO.UseSkill](API-UO-UseSkill)

```text
UO.UseSkill(skillName:String) -> Integer
UO.UseSkill(SkillName:Any) -> Any
UO.UseSkill(skillName:Any, target:Any) -> Integer
UO.UseSkill(skill:Any, target:Any, distance:Any) -> Integer
UO.UseSkill(skill:Any, target:Any, distance:Any, notoriety:Any) -> Integer
UO.UseSkill(skill:Any, target:Any, distance:Any, notoriety:Any, nearest:Any) -> Integer
UO.UseSkill(skill:Any, target:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Integer
UO.UseSkill(skill:Any, target:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, waitTarget:Any) -> Integer
```


### [UO.UseType](API-UO-UseType)

```text
UO.UseType(type:Integer) -> Integer
UO.UseType(type:String) -> Integer
UO.UseType(type:Integer, color:Integer) -> Integer
UO.UseType(type:String, color:String) -> Integer
UO.UseType(type:Integer, color:String) -> Integer
UO.UseType(type:String, color:Integer) -> Integer
UO.UseType(ObjType:Any, Color:Any) -> Any
UO.UseType(type:Any, color:Any, container:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any) -> Integer
UO.UseType(type:Any, color:Any, container:Any, distance:Any, nearest:Any, maxZ:Any) -> Integer
```


### [UO.UseVirtue](API-UO-UseVirtue)

```text
UO.UseVirtue(VirtueName:Any) -> Any
```


### [UO.UseWorldObject](API-UO-UseWorldObject)

```text
UO.UseWorldObject(serialOrName:Any) -> Unit
```


### [UO.VendorMenu](API-UO-VendorMenu)

```text
UO.VendorMenu(vendor:Any) -> Unit
UO.VendorMenu(menu:Any, choice:Any) -> Unit
```


### [UO.Version](API-UO-Version)

```text
UO.Version() -> Unit
```


### [UO.Wait](API-UO-Wait)

```text
UO.Wait(WaitTimeMS:Any) -> Unit
```


### [UO.WaitForClientTargetResponse](API-UO-WaitForClientTargetResponse)

```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```


### [UO.WaitForTarget](API-UO-WaitForTarget)

```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```


### [UO.WaitGump](API-UO-WaitGump)

```text
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
```


### [UO.WaitGumpCheck](API-UO-WaitGumpCheck)

```text
UO.WaitGumpCheck(index:Any, state:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any, index3:Any, state3:Any) -> Unit
```


### [UO.WaitGumpEntry](API-UO-WaitGumpEntry)

```text
UO.WaitGumpEntry(index:Any, text:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any, index3:Any, text3:Any) -> Unit
```


### [UO.Waiting](API-UO-Waiting)

```text
UO.Waiting() -> Integer
```


### [UO.WaitingForJournalText](API-UO-WaitingForJournalText)

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```


### [UO.WaitingForMenu](API-UO-WaitingForMenu)

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```


### [UO.WaitingMenu](API-UO-WaitingMenu)

```text
UO.WaitingMenu() -> Integer
```


### [UO.WaitJournalLine](API-UO-WaitJournalLine)

```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```


### [UO.WaitJournalLineSystem](API-UO-WaitJournalLineSystem)

```text
UO.WaitJournalLineSystem(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```


### [UO.WaitMenu](API-UO-WaitMenu)

```text
UO.WaitMenu(prompt:String, choice:String) -> Unit
UO.WaitMenu(MenuCaption:Any, ElementCaption:Any) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String, prompt3:String, choice3:String) -> Unit
```


### [UO.WaitTarget](API-UO-WaitTarget)

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```


### [UO.WaitTargetGround](API-UO-WaitTargetGround)

```text
UO.WaitTargetGround(type:Any) -> Unit
UO.WaitTargetGround(type:Any, color:Any) -> Unit
```


### [UO.WaitTargetLast](API-UO-WaitTargetLast)

```text
UO.WaitTargetLast() -> Unit
```


### [UO.WaitTargetObject](API-UO-WaitTargetObject)

```text
UO.WaitTargetObject(id:String) -> Unit
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
```


### [UO.WaitTargetObjectType](API-UO-WaitTargetObjectType)

```text
UO.WaitTargetObjectType(id:Any, type:Any) -> Unit
UO.WaitTargetObjectType(id:Any, type:Any, color:Any) -> Unit
```


### [UO.WaitTargetSelf](API-UO-WaitTargetSelf)

```text
UO.WaitTargetSelf() -> Unit
```


### [UO.WaitTargetTile](API-UO-WaitTargetTile)

```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
```


### [UO.WaitTargetType](API-UO-WaitTargetType)

```text
UO.WaitTargetType(type:Any) -> Unit
UO.WaitTargetType(type:Any, color:Any) -> Unit
```


### [UO.WaitTargetXYZ](API-UO-WaitTargetXYZ)

```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```


### [UO.WaitTextEntry](API-UO-WaitTextEntry)

```text
UO.WaitTextEntry(Value:Any) -> Unit
```


### [UO.WarMode](API-UO-WarMode)

```text
UO.WarMode() -> Integer
UO.WarMode(mode:Integer) -> Unit
```


### [UO.WarTargetID](API-UO-WarTargetID)

```text
UO.WarTargetID() -> Any
```


### [UO.WearItem](API-UO-WearItem)

```text
UO.WearItem(Layer:Any, ObjID:Any) -> Any
```


### [UO.Weight](API-UO-Weight)

```text
UO.Weight() -> Integer
```


### [UO.WorldNum](API-UO-WorldNum)

```text
UO.WorldNum() -> Any
```


### [UO.X](API-UO-X)

```text
UO.X() -> Integer
```


### [UO.Y](API-UO-Y)

```text
UO.Y() -> Integer
```


### [UO.Z](API-UO-Z)

```text
UO.Z() -> Integer
```

### [UO.Follow](API-UO-Follow)

```text
UO.Follow() -> Integer
UO.Follow(target:Any) -> Integer
UO.Follow(target:Any, distance:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any) -> Integer
UO.Follow(target:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any) -> Integer
UO.Follow(x:Any, y:Any, z:Any, distance:Any, running:Any, stopConditions:Any) -> Integer
```

### [UO.SetClassMask](API-UO-SetClassMask)

```text
UO.SetClassMask(name:Any, required:Any) -> Integer
UO.SetClassMask(name:Any, required:Any, forbidden:Any) -> Integer
```

### [UO.ClearClassMask](API-UO-ClearClassMask)

```text
UO.ClearClassMask() -> Integer
UO.ClearClassMask(name:Any) -> Integer
```
