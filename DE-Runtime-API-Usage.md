[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Praktische Nutzung der Laufzeit API

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [API](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes)

- [UO.ActivateHandle](DE-UO-Topic-client-ui#uoactivatehandle)
- [UO.Alarm](DE-UO-Topic-sound-visual-environment#uoalarm)
- [UO.CancelTarget](DE-UO-Topic-targeting#uocanceltarget)
- [UO.Cast](DE-UO-Topic-magic#uocast-1)
- [UO.ClientRequestObjectTarget](DE-UO-Topic-targeting#uoclientrequestobjecttarget)
- [UO.ClientTargetResponse](DE-UO-Topic-targeting#uoclienttargetresponse)
- [UO.Exists](DE-UO-Topic-items#uoexists)
- [UO.FindAnyType](DE-UO-Topic-search#uofindanytype)
- [UO.GetGumpCount](DE-UO-Topic-gumps#uogetgumpcount)
- [UO.GetX](DE-UO-Topic-world-geometry#uogetx)
- [UO.GetY](DE-UO-Topic-world-geometry#uogety)
- [UO.GetZ](DE-UO-Topic-world-geometry-Part-2#uogetz)
- [UO.Hide](DE-UO-Topic-client-ui#uohide)
- [UO.Info](DE-UO-Topic-diagnostics-introspection#uoinfo)
- [UO.InfoGump](DE-UO-Topic-diagnostics-introspection#uoinfogump-1)
- [UO.InfoGumps](DE-UO-Topic-diagnostics-introspection#uoinfogumps)
- [UO.Move](DE-UO-Topic-movement#uomove)
- [UO.NewMoveXY](DE-UO-Topic-movement-Part-2#uonewmovexy)
- [UO.Print](DE-UO-Topic-client-ui#uoprint-1)
- [UO.SetMulPath](DE-UO-Topic-profiles-configuration#uosetmulpath)
- [UO.SetShowZ](DE-UO-Topic-client-ui#uosetshowz)
- [UO.ShutdownWindows](DE-UO-Topic-conversion-compatibility#uoshutdownwindows)
- [UO.TargetToObject](DE-UO-Topic-targeting#uotargettoobject)
- [UO.Timer](DE-UO-Topic-scripts-runtime#uotimer)
- [UO.UseObject](DE-UO-Topic-items-Part-2#uouseobject)
- [UO.UseSkill](DE-UO-Topic-skills#uouseskill-1)
- [UO.WaitForClientTargetResponse](DE-UO-Topic-targeting#uowaitforclienttargetresponse)
- [UO.WaitForTarget](DE-UO-Topic-targeting#uowaitfortarget)
- [UO.WaitTargetObject](DE-UO-Topic-targeting#uowaittargetobject-1)
- [UO.X](DE-UO-Topic-world-geometry-Part-2#uox)
- [UO.Y](DE-UO-Topic-world-geometry-Part-2#uoy)
- [UO.Z](DE-UO-Topic-world-geometry-Part-2#uoz)
<!-- GAMEPLAY-API -->

## Ausführungszustand und Spieleinstellungen

- [UO.AutoloadFile](DE-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) — Auswahl der Startdatei.
- [UO.AutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) — Verzögerung automatischer Käufe.
- [UO.AutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) — automatisches Kaufen.
- [UO.AutoBuyLists](DE-UO-Topic-gameplay-settings-Part-2#uoautobuylists) — Listen mit Kaufregeln.
- [UO.AutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) — Kaufregeln.
- [UO.AutoCloseDoorDelayMs](DE-UO-Topic-gameplay-settings#uoautoclosedoordelayms) — Verzögerung beim Türschließen.
- [UO.AutoCloseDoors](DE-UO-Topic-gameplay-settings#uoautoclosedoors) — Türen hinter dem Spieler schließen.
- [UO.AutoLootBagSerial](DE-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) — Zieltasche für Beute.
- [UO.AutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) — Verzögerung beim Beutesammeln.
- [UO.AutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) — automatisches Beutesammeln.
- [UO.AutoLootFromGround](DE-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) — Beute vom Boden aufnehmen.
- [UO.AutoLootLists](DE-UO-Topic-gameplay-settings-Part-2#uoautolootlists) — Listen mit Beuteregeln.
- [UO.AutoLootRange](DE-UO-Topic-gameplay-settings-Part-2#uoautolootrange) — Suchradius für Beute.
- [UO.AutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uoautolootrules) — Beuteregeln.
- [UO.AutoNavigateAroundObstacles](DE-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) — Hindernisse bei Step-Befehlen umgehen.
- [UO.AutoSellDelay](DE-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) — Verzögerung automatischer Verkäufe.
- [UO.AutoSellEnabled](DE-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) — automatisches Verkaufen.
- [UO.AutoSellLists](DE-UO-Topic-gameplay-settings-Part-2#uoautoselllists) — Listen mit Verkaufsregeln.
- [UO.AutoSellRules](DE-UO-Topic-gameplay-settings-Part-2#uoautosellrules) — Verkaufsregeln.
- [UO.ObstacleLookAhead](DE-UO-Topic-gameplay-settings#uoobstaclelookahead) — Vorausschau auf dem Weg.
- [UO.ObstacleScanDistance](DE-UO-Topic-gameplay-settings#uoobstaclescandistance) — seitliches Umgehungsbudget.
- [UO.ViewRange](DE-UO-Topic-gameplay-settings#uoviewrange) — angeforderte Sichtweite.
- [UO.IgnoreDistanceCheck](DE-UO-Topic-gameplay-settings#uoignoredistancecheck) — lokale Entfernungsprüfung überspringen.
- [UO.IgnoreStaminaCheck](DE-UO-Topic-gameplay-settings#uoignorestaminacheck) — lokale Ausdauerschwelle überspringen.
- [UO.KeepGumpOpen](DE-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) — Spielfenster geöffnet halten.
- [UO.YokoAutoloadFile](DE-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) — Auswahl der Startdatei.
- [UO.YokoCommandPrefix](DE-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) — Präfix für Chatbefehle.
- [UO.YokoPauseScriptsOnDisconnect](DE-UO-Topic-gameplay-settings#uoyokopausescriptsondisconnect) — Pause bei Verbindungsverlust.
- [UO.YokoSingleProcedureExecution](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureexecution) — Zulassung einer einzigen Prozedur.
- [UO.YokoSingleProcedurePerFile](DE-UO-Topic-gameplay-settings#uoyokosingleprocedureperfile) — Prozeduren derselben Datei nacheinander ausführen.
