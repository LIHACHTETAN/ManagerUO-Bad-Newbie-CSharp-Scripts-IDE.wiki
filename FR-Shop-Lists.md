# Achat et vente : propriétaires des règles et offres du marchand

[Українська](Shop-Lists) · [English](EN-Shop-Lists) · [Русский](RU-Shop-Lists) · [Deutsch](DE-Shop-Lists) · [Français](FR-Shop-Lists) · [Italiano](IT-Shop-Lists) · [Español](ES-Shop-Lists) · [繁體中文](ZH-TW-Shop-Lists) · [日本語](JA-Shop-Lists) · [한국어](KO-Shop-Lists)

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

L’automatisme du script fonctionne pendant son exécution ; la fin ou Stop retire son contrôleur. Dans cet exemple, 5000 est une attente en millisecondes pendant laquelle vous ouvrez manuellement l’offre du PNJ voulu. Configurer une règle n’ouvre pas le commerce et ne confirme aucune transaction.

Crée, remplace ou supprime une règle dans la liste default de cette exécution. Une nouvelle règle est activée, mais une liste désactivée ne l’est pas automatiquement. Le profil graphique ne change pas.

-1 ou 65535 accepte toute couleur ;0 signifie sans teinte. Utilisez 0…65534 pour une couleur précise.

Limite positive d’unités par offre, plafonnée à 65535. Zéro ou un nombre négatif supprime la règle, contrairement à Amount=0 du DTO typé. Ce n’est pas un stock cible du sac.

Vide les règles d’achat/vente de ce propriétaire et désactive les deux automatismes. Les définitions de listes et règles de butin restent intactes. Une demande déjà envoyée au serveur n’est pas annulée.

Valeur initiale: Buy/Sell `color=-1`, `quantity=1`; Buy `maxPrice=0`, `name=""`.

C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

## Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

### règles d’achat

```csharp
UO.BackNewbieAutoBuyRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoBuyLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

### règles de vente

```csharp
UO.BackNewbieAutoSellRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoSellLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
```

### UO.GetShopList

```csharp
foreach (string row in UO.GetShopList())
    UO.Print(row);
```

[UO.AutoBuy](FR-UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](FR-UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](FR-UO-Topic-shops-vendors#uoautosell) · [UO.Buy](FR-UO-Topic-shops-vendors#uobuy) · [UO.Sell](FR-UO-Topic-shops-vendors#uosell) · [UO.ClearShopList](FR-UO-Topic-shops-vendors#uoclearshoplist) · [UO.GetShopList](FR-UO-Topic-shops-vendors#uogetshoplist) · [UO.SendShopReply](FR-UO-Topic-shops-vendors#uosendshopreply)
