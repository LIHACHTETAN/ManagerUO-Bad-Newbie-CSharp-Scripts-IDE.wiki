[Українська](Runtime-API-Usage) · [Русский](RU-Runtime-API-Usage) · [English](EN-Runtime-API-Usage) · [Deutsch](DE-Runtime-API-Usage) · [Français](FR-Runtime-API-Usage) · [Italiano](IT-Runtime-API-Usage) · [Español](ES-Runtime-API-Usage) · [繁體中文](ZH-TW-Runtime-API-Usage) · [日本語](JA-Runtime-API-Usage) · [한국어](KO-Runtime-API-Usage)

# Utilisation pratique du runtime API

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [API](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes)

- [UO.ActivateHandle](FR-UO-Topic-client-ui#uo-activatehandle)
- [UO.Alarm](FR-UO-Topic-sound-visual-environment#uo-alarm)
- [UO.CancelTarget](FR-UO-Topic-targeting#uo-canceltarget)
- [UO.Cast](FR-UO-Topic-magic#uo-cast)
- [UO.ClientRequestObjectTarget](FR-UO-Topic-targeting#uo-clientrequestobjecttarget)
- [UO.ClientTargetResponse](FR-UO-Topic-targeting#uo-clienttargetresponse)
- [UO.Exists](FR-UO-Topic-items#uo-exists)
- [UO.FindAnyType](FR-UO-Topic-search#uo-findanytype)
- [UO.GetGumpCount](FR-UO-Topic-gumps#uo-getgumpcount)
- [UO.GetX](FR-UO-Topic-world-geometry#uo-getx)
- [UO.GetY](FR-UO-Topic-world-geometry#uo-gety)
- [UO.GetZ](FR-UO-Topic-world-geometry-Part-2#uo-getz)
- [UO.Hide](FR-UO-Topic-client-ui#uo-hide)
- [UO.Info](FR-UO-Topic-diagnostics-introspection#uo-info)
- [UO.InfoGump](FR-UO-Topic-diagnostics-introspection#uo-infogump)
- [UO.InfoGumps](FR-UO-Topic-diagnostics-introspection#uo-infogumps)
- [UO.Move](FR-UO-Topic-movement#uo-move)
- [UO.Print](FR-UO-Topic-client-ui#uo-print)
- [UO.SetMulPath](FR-UO-Topic-profiles-configuration#uo-setmulpath)
- [UO.SetShowZ](FR-UO-Topic-client-ui#uo-setshowz)
- [UO.ShutdownWindows](FR-UO-Topic-conversion-compatibility#uo-shutdownwindows)
- [UO.TargetToObject](FR-UO-Topic-targeting#uo-targettoobject)
- [UO.Timer](FR-UO-Topic-scripts-runtime#uo-timer)
- [UO.UseObject](FR-UO-Topic-items-Part-2#uo-useobject)
- [UO.UseSkill](FR-UO-Topic-skills#uo-useskill)
- [UO.WaitForClientTargetResponse](FR-UO-Topic-targeting#uo-waitforclienttargetresponse)
- [UO.WaitForTarget](FR-UO-Topic-targeting#uo-waitfortarget)
- [UO.WaitTargetObject](FR-UO-Topic-targeting#uo-waittargetobject)
- [UO.X](FR-UO-Topic-world-geometry-Part-2#uo-x)
- [UO.Y](FR-UO-Topic-world-geometry-Part-2#uo-y)
- [UO.Z](FR-UO-Topic-world-geometry-Part-2#uo-z)
<!-- GAMEPLAY-API -->

## État d’exécution et paramètres de jeu

- [UO.AutoloadFile](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — sélection du fichier de démarrage.
- [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — délai des achats automatiques.
- [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — achat automatique.
- [UO.AutoBuyLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — listes de règles d’achat.
- [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — règles d’achat.
- [UO.AutoCloseDoorDelayMs](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) — délai de fermeture des portes.
- [UO.AutoCloseDoors](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) — fermeture des portes derrière le joueur.
- [UO.AutoLootBagSerial](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — sac de destination du butin.
- [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — délai de ramassage du butin.
- [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — ramassage automatique du butin.
- [UO.AutoLootFromGround](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — ramassage au sol.
- [UO.AutoLootLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — listes de règles de butin.
- [UO.AutoLootRange](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — rayon de ramassage.
- [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — règles de butin.
- [UO.AutoNavigateAroundObstacles](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) — évitement des obstacles pour Step.
- [UO.AutoSellDelay](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — délai des ventes automatiques.
- [UO.AutoSellEnabled](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — vente automatique.
- [UO.AutoSellLists](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — listes de règles de vente.
- [UO.AutoSellRules](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — règles de vente.
- [UO.ObstacleLookAhead](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) — anticipation du trajet.
- [UO.ObstacleScanDistance](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) — budget latéral de contournement.
- [UO.ViewRange](FR-UO-Topic-gameplay-settings#uo-viewrange) — portée de visibilité demandée.
- [UO.IgnoreDistanceCheck](FR-UO-Topic-gameplay-settings#uo-ignoredistancecheck) — désactivation de la vérification locale de distance.
- [UO.IgnoreStaminaCheck](FR-UO-Topic-gameplay-settings#uo-ignorestaminacheck) — désactivation du seuil local d’endurance.
- [UO.KeepGumpOpen](FR-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — maintien d’une fenêtre de jeu ouverte.
- [UO.CommandPrefix](FR-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — préfixe des commandes du chat.
- [UO.PauseScriptsOnDisconnect](FR-UO-Topic-gameplay-settings#uo-pausescriptsondisconnect) — pause après une perte de connexion.
- [UO.SingleProcedureExecution](FR-UO-Topic-gameplay-settings#uo-singleprocedureexecution) — admission d’une seule procédure.
- [UO.SingleProcedurePerFile](FR-UO-Topic-gameplay-settings#uo-singleprocedureperfile) — exécution séquentielle des procédures d’un fichier.
