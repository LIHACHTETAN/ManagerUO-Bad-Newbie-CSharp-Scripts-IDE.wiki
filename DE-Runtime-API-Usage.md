[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Praktische Nutzung der Laufzeit API

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [API](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes)

- [UO.ActivateHandle](DE-UO-Topic-client-ui#uo-activatehandle)
- [UO.Alarm](DE-UO-Topic-sound-visual-environment#uo-alarm)
- [UO.CancelTarget](DE-UO-Topic-targeting#uo-canceltarget)
- [UO.Cast](DE-UO-Topic-magic#uo-cast)
- [UO.ClientRequestObjectTarget](DE-UO-Topic-targeting#uo-clientrequestobjecttarget)
- [UO.ClientTargetResponse](DE-UO-Topic-targeting#uo-clienttargetresponse)
- [UO.Exists](DE-UO-Topic-items#uo-exists)
- [UO.FindAnyType](DE-UO-Topic-search#uo-findanytype)
- [UO.GetGumpCount](DE-UO-Topic-gumps#uo-getgumpcount)
- [UO.GetX](DE-UO-Topic-world-geometry#uo-getx)
- [UO.GetY](DE-UO-Topic-world-geometry#uo-gety)
- [UO.GetZ](DE-UO-Topic-world-geometry-Part-2#uo-getz)
- [UO.Hide](DE-UO-Topic-client-ui#uo-hide)
- [UO.Info](DE-UO-Topic-diagnostics-introspection#uo-info)
- [UO.InfoGump](DE-UO-Topic-diagnostics-introspection#uo-infogump)
- [UO.InfoGumps](DE-UO-Topic-diagnostics-introspection#uo-infogumps)
- [UO.Move](DE-UO-Topic-movement#uo-move)
- [UO.Print](DE-UO-Topic-client-ui#uo-print)
- [UO.SetMulPath](DE-UO-Topic-profiles-configuration#uo-setmulpath)
- [UO.SetShowZ](DE-UO-Topic-client-ui#uo-setshowz)
- [UO.ShutdownWindows](DE-UO-Topic-conversion-compatibility#uo-shutdownwindows)
- [UO.TargetToObject](DE-UO-Topic-targeting#uo-targettoobject)
- [UO.Timer](DE-UO-Topic-scripts-runtime#uo-timer)
- [UO.UseObject](DE-UO-Topic-items-Part-2#uo-useobject)
- [UO.UseSkill](DE-UO-Topic-skills#uo-useskill)
- [UO.WaitForClientTargetResponse](DE-UO-Topic-targeting#uo-waitforclienttargetresponse)
- [UO.WaitForTarget](DE-UO-Topic-targeting#uo-waitfortarget)
- [UO.WaitTargetObject](DE-UO-Topic-targeting#uo-waittargetobject)
- [UO.X](DE-UO-Topic-world-geometry-Part-2#uo-x)
- [UO.Y](DE-UO-Topic-world-geometry-Part-2#uo-y)
- [UO.Z](DE-UO-Topic-world-geometry-Part-2#uo-z)
<!-- GAMEPLAY-API -->

## Ausführungszustand und Spieleinstellungen

- [UO.AutoloadFile](DE-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — Auswahl der Startdatei.
- [UO.AutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — Verzögerung automatischer Käufe.
- [UO.AutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — automatisches Kaufen.
- [UO.AutoBuyLists](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — Listen mit Kaufregeln.
- [UO.AutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — Kaufregeln.
- [UO.AutoCloseDoorDelayMs](DE-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — Verzögerung beim Türschließen.
- [UO.AutoCloseDoors](DE-UO-Topic-gameplay-settings#uo-autoclosedoors) — Türen hinter dem Spieler schließen.
- [UO.AutoLootBagSerial](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — Zieltasche für Beute.
- [UO.AutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — Verzögerung beim Beutesammeln.
- [UO.AutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — automatisches Beutesammeln.
- [UO.AutoLootFromGround](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — Beute vom Boden aufnehmen.
- [UO.AutoLootLists](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — Listen mit Beuteregeln.
- [UO.AutoLootRange](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — Suchradius für Beute.
- [UO.AutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — Beuteregeln.
- [UO.AutoNavigateAroundObstacles](DE-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — Hindernisse bei Step-Befehlen umgehen.
- [UO.AutoSellDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — Verzögerung automatischer Verkäufe.
- [UO.AutoSellEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — automatisches Verkaufen.
- [UO.AutoSellLists](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — Listen mit Verkaufsregeln.
- [UO.AutoSellRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — Verkaufsregeln.
- [UO.ObstacleLookAhead](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead) — Vorausschau auf dem Weg.
- [UO.ObstacleScanDistance](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance) — seitliches Umgehungsbudget.
- [UO.ViewRange](DE-UO-Topic-gameplay-settings#uo-viewrange) — angeforderte Sichtweite.
- [UO.IgnoreDistanceCheck](DE-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — lokale Entfernungsprüfung überspringen.
- [UO.IgnoreStaminaCheck](DE-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — lokale Ausdauerschwelle überspringen.
- [UO.KeepGumpOpen](DE-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — Spielfenster geöffnet halten.
- [UO.CommandPrefix](DE-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — Präfix für Chatbefehle.
- [UO.PauseScriptsOnDisconnect](DE-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — Pause bei Verbindungsverlust.
- [UO.SingleProcedureExecution](DE-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — Zulassung einer einzigen Prozedur.
- [UO.SingleProcedurePerFile](DE-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — Prozeduren derselben Datei nacheinander ausführen.
