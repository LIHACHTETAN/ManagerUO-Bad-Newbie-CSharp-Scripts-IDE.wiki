[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# État d’exécution et paramètres de jeu — 2

[Home](FR-Home) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings)

[1](FR-UO-Topic-gameplay-settings) · [2](FR-UO-Topic-gameplay-settings-Part-2) · [3](FR-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoBuyDelay](#uoautobuydelay) — délai des achats automatiques.
- [UO.AutoBuyEnabled](#uoautobuyenabled) — achat automatique.
- [UO.AutoBuyLists](#uoautobuylists) — listes de règles d’achat.
- [UO.AutoBuyRules](#uoautobuyrules) — règles d’achat.
- [UO.AutoLootBagSerial](#uoautolootbagserial) — sac de destination du butin.
- [UO.AutoLootDelay](#uoautolootdelay) — délai de ramassage du butin.
- [UO.AutoLootEnabled](#uoautolootenabled) — ramassage automatique du butin.
- [UO.AutoLootFromGround](#uoautolootfromground) — ramassage au sol.
- [UO.AutoLootLists](#uoautolootlists) — listes de règles de butin.
- [UO.AutoLootRange](#uoautolootrange) — rayon de ramassage.
- [UO.AutoLootRules](#uoautolootrules) — règles de butin.
- [UO.AutoSellDelay](#uoautoselldelay) — délai des ventes automatiques.
- [UO.AutoSellEnabled](#uoautosellenabled) — vente automatique.
- [UO.AutoSellLists](#uoautoselllists) — listes de règles de vente.
- [UO.AutoSellRules](#uoautosellrules) — règles de vente.

---

<a name="uo-autobuydelay"></a>
## UO.AutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautobuydelay)

<a name="uo-autobuydelay-signatures"></a>
### Signatures C#

```csharp
int UO.AutoBuyDelay();
void UO.AutoBuyDelay(int value);
```

<a name="uo-autobuydelay-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — délai des achats automatiques.

<a name="uo-autobuydelay-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | délai des achats automatiques. millisecondes. La valeur est bornée à 0…65535. |

Aucun paramètre. → getter.

<a name="uo-autobuydelay-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `3`.

<a name="uo-autobuydelay-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autobuydelay-behavior"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autobuydelay-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.AutoBuyDelay();
UO.Print("AutoBuyDelay: " + current);
```

```csharp
UO.AutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-autobuydelay-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoBuyDelay
,AutoBuyDelay 250
```

<a name="uo-autobuydelay-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) · [UO.AutoBuyLists](FR-UO-Topic-gameplay-settings-Part-2#uoautobuylists)

---

<a name="uo-autobuyenabled"></a>
## UO.AutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled)

<a name="uo-autobuyenabled-signatures"></a>
### Signatures C#

```csharp
bool UO.AutoBuyEnabled();
void UO.AutoBuyEnabled(bool value);
```

<a name="uo-autobuyenabled-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — achat automatique.

<a name="uo-autobuyenabled-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-autobuyenabled-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-autobuyenabled-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autobuyenabled-behavior"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-autobuyenabled-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoBuyEnabled();
UO.Print("AutoBuyEnabled: " + current);
```

```csharp
UO.AutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.AutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autobuyenabled-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoBuyEnabled
,AutoBuyEnabled true
```

<a name="uo-autobuyenabled-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) · [UO.AutoBuyLists](FR-UO-Topic-gameplay-settings-Part-2#uoautobuylists)

---

<a name="uo-autobuylists"></a>
## UO.AutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uoautobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautobuylists)

<a name="uo-autobuylists-signatures"></a>
### Signatures C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoBuyLists();
void UO.AutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autobuylists-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — listes de règles d’achat.

<a name="uo-autobuylists-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="uo-autobuylists-returns"></a>
### Valeur renvoyée

`GameplayRuleList[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autobuylists-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autobuylists-behavior"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="uo-autobuylists-fields"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Enabled` / `enabled` | `bool` | `true` active la politique indiquée ; `false` la désactive. |


<a name="uo-autobuylists-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
foreach (var list in UO.AutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoBuyLists().Length);
```

<a name="uo-autobuylists-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoBuyLists
,AutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autobuylists-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyrules)

---

<a name="uo-autobuyrules"></a>
## UO.AutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uoautobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautobuyrules)

<a name="uo-autobuyrules-signatures"></a>
### Signatures C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoBuyRules();
void UO.AutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autobuyrules-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — règles d’achat.

<a name="uo-autobuyrules-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="uo-autobuyrules-returns"></a>
### Valeur renvoyée

`GameplayItemRule[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[]`.

<a name="uo-autobuyrules-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autobuyrules-behavior"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="uo-autobuyrules-fields"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Graphic` / `graphic` | `ushort` | Graphique/type exact de l’objet, 0…65535, pas son serial. |
| `Hue` / `hue` | `ushort` | Couleur exacte 0…65535 si AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accepte toutes les couleurs. |
| `Amount` / `amount` | `ushort` | 0 signifie toute la pile disponible ; sinon limite de quantité. Chez un vendeur, elle couvre les lignes correspondantes de cette règle dans une offre. |
| `MaxPrice` / `max_price` | `uint` | Prix unitaire maximal d’une offre du vendeur ; 0 signifie illimité. Inutilisé pour le butin. |
| `MatchName` / `match_name` | `string` | Fragment facultatif du nom, insensible à la casse ; vide accepte tout nom. |
| `Enabled` / `enabled` | `bool` | La règle agit seulement si true et si sa liste a aussi Enabled=true. |


<a name="uo-autobuyrules-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.AutoBuyRules().Length);
```

<a name="uo-autobuyrules-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoBuyRules
,AutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-autobuyrules-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [UO.AutoBuyLists](FR-UO-Topic-gameplay-settings-Part-2#uoautobuylists)

---

<a name="uo-autolootbagserial"></a>
## UO.AutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautolootbagserial)

<a name="uo-autolootbagserial-signatures"></a>
### Signatures C#

```csharp
uint UO.AutoLootBagSerial();
void UO.AutoLootBagSerial(uint value);
```

<a name="uo-autolootbagserial-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — sac de destination du butin.

<a name="uo-autolootbagserial-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `uint` | Identifiant serial d’un conteneur chargé ; `0` désigne le sac à dos actuel. Choisir un sac inconnu ou inadapté ne le rend pas accessible. |

Aucun paramètre. → getter.

<a name="uo-autolootbagserial-returns"></a>
### Valeur renvoyée

`uint` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `0`.

<a name="uo-autolootbagserial-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autolootbagserial-behavior"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-autolootbagserial-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
uint current = UO.AutoLootBagSerial();
UO.Print("AutoLootBagSerial: " + current);
```

```csharp
UO.AutoLootBagSerial(0u);
uint configuredBag = UO.AutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-autolootbagserial-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootBagSerial
,AutoLootBagSerial 0u
```

<a name="uo-autolootbagserial-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uoautolootrules)

---

<a name="uo-autolootdelay"></a>
## UO.AutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautolootdelay)

<a name="uo-autolootdelay-signatures"></a>
### Signatures C#

```csharp
int UO.AutoLootDelay();
void UO.AutoLootDelay(int value);
```

<a name="uo-autolootdelay-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — délai de ramassage du butin.

<a name="uo-autolootdelay-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | délai de ramassage du butin. millisecondes. La valeur est bornée à 0…10000. |

Aucun paramètre. → getter.

<a name="uo-autolootdelay-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `600`.

<a name="uo-autolootdelay-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autolootdelay-behavior"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autolootdelay-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.AutoLootDelay();
UO.Print("AutoLootDelay: " + current);
```

```csharp
UO.AutoLootDelay(750);
UO.Print("Applied: " + UO.AutoLootDelay());
```

<a name="uo-autolootdelay-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootDelay
,AutoLootDelay 750
```

<a name="uo-autolootdelay-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uoautolootrules) · [UO.AutoLootLists](FR-UO-Topic-gameplay-settings-Part-2#uoautolootlists)

---

<a name="uo-autolootenabled"></a>
## UO.AutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautolootenabled)

<a name="uo-autolootenabled-signatures"></a>
### Signatures C#

```csharp
bool UO.AutoLootEnabled();
void UO.AutoLootEnabled(bool value);
```

<a name="uo-autolootenabled-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — ramassage automatique du butin.

<a name="uo-autolootenabled-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-autolootenabled-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-autolootenabled-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autolootenabled-behavior"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`YokoGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-autolootenabled-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoLootEnabled();
UO.Print("AutoLootEnabled: " + current);
```

```csharp
UO.AutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.AutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autolootenabled-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootEnabled
,AutoLootEnabled true
```

<a name="uo-autolootenabled-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uoautolootrules) · [UO.AutoLootLists](FR-UO-Topic-gameplay-settings-Part-2#uoautolootlists)

---

<a name="uo-autolootfromground"></a>
## UO.AutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uoautolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautolootfromground)

<a name="uo-autolootfromground-signatures"></a>
### Signatures C#

```csharp
bool UO.AutoLootFromGround();
void UO.AutoLootFromGround(bool value);
```

<a name="uo-autolootfromground-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — ramassage au sol.

<a name="uo-autolootfromground-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-autolootfromground-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-autolootfromground-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autolootfromground-behavior"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootfromground-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoLootFromGround();
UO.Print("AutoLootFromGround: " + current);
```

```csharp
UO.AutoLootFromGround(true);
UO.AutoLootRange(2);
UO.Print("Ground sources: " + UO.AutoLootFromGround());
```

<a name="uo-autolootfromground-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootFromGround
,AutoLootFromGround true
```

<a name="uo-autolootfromground-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uoautolootrules)

---

<a name="uo-autolootlists"></a>
## UO.AutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uoautolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautolootlists)

<a name="uo-autolootlists-signatures"></a>
### Signatures C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoLootLists();
void UO.AutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autolootlists-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — listes de règles de butin.

<a name="uo-autolootlists-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="uo-autolootlists-returns"></a>
### Valeur renvoyée

`GameplayRuleList[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autolootlists-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autolootlists-behavior"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="uo-autolootlists-fields"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Enabled` / `enabled` | `bool` | `true` active la politique indiquée ; `false` la désactive. |


<a name="uo-autolootlists-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
foreach (var list in UO.AutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoLootLists().Length);
```

<a name="uo-autolootlists-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootLists
,AutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autolootlists-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uoautolootrules)

---

<a name="uo-autolootrange"></a>
## UO.AutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uoautolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautolootrange)

<a name="uo-autolootrange-signatures"></a>
### Signatures C#

```csharp
int UO.AutoLootRange();
void UO.AutoLootRange(int value);
```

<a name="uo-autolootrange-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — rayon de ramassage.

<a name="uo-autolootrange-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | rayon de ramassage. cases du monde. La valeur est bornée à 0…30. |

Aucun paramètre. → getter.

<a name="uo-autolootrange-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `2`.

<a name="uo-autolootrange-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autolootrange-behavior"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootrange-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.AutoLootRange();
UO.Print("AutoLootRange: " + current);
```

```csharp
UO.AutoLootRange(3);
UO.Print("Applied: " + UO.AutoLootRange());
```

<a name="uo-autolootrange-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootRange
,AutoLootRange 3
```

<a name="uo-autolootrange-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [UO.AutoLootRules](FR-UO-Topic-gameplay-settings-Part-2#uoautolootrules)

---

<a name="uo-autolootrules"></a>
## UO.AutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uoautolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautolootrules)

<a name="uo-autolootrules-signatures"></a>
### Signatures C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoLootRules();
void UO.AutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autolootrules-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — règles de butin.

<a name="uo-autolootrules-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="uo-autolootrules-returns"></a>
### Valeur renvoyée

`GameplayItemRule[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[]`.

<a name="uo-autolootrules-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autolootrules-behavior"></a>
### Comportement réel

Un contrôleur de session distinct examine les objets déjà chargés et les règles activées. Il lui faut un conteneur/cadavre accessible ou le ramassage au sol autorisé, et un sac adapté. La lecture ne charge aucun contenu caché ; le serveur confirme le déplacement. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="uo-autolootrules-fields"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Graphic` / `graphic` | `ushort` | Graphique/type exact de l’objet, 0…65535, pas son serial. |
| `Hue` / `hue` | `ushort` | Couleur exacte 0…65535 si AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accepte toutes les couleurs. |
| `Amount` / `amount` | `ushort` | 0 signifie toute la pile disponible ; sinon limite de quantité. Chez un vendeur, elle couvre les lignes correspondantes de cette règle dans une offre. |
| `MaxPrice` / `max_price` | `uint` | Prix unitaire maximal d’une offre du vendeur ; 0 signifie illimité. Inutilisé pour le butin. |
| `MatchName` / `match_name` | `string` | Fragment facultatif du nom, insensible à la casse ; vide accepte tout nom. |
| `Enabled` / `enabled` | `bool` | La règle agit seulement si true et si sa liste a aussi Enabled=true. |


<a name="uo-autolootrules-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.AutoLootRules().Length);
```

<a name="uo-autolootrules-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoLootRules
,AutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autolootrules-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoLootEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautolootenabled) · [UO.AutoLootDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautolootdelay) · [UO.AutoLootLists](FR-UO-Topic-gameplay-settings-Part-2#uoautolootlists)

---

<a name="uo-autoselldelay"></a>
## UO.AutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uoautoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautoselldelay)

<a name="uo-autoselldelay-signatures"></a>
### Signatures C#

```csharp
int UO.AutoSellDelay();
void UO.AutoSellDelay(int value);
```

<a name="uo-autoselldelay-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — délai des ventes automatiques.

<a name="uo-autoselldelay-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `int` | délai des ventes automatiques. millisecondes. La valeur est bornée à 0…65535. |

Aucun paramètre. → getter.

<a name="uo-autoselldelay-returns"></a>
### Valeur renvoyée

`int` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `3`.

<a name="uo-autoselldelay-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autoselldelay-behavior"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autoselldelay-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
int current = UO.AutoSellDelay();
UO.Print("AutoSellDelay: " + current);
```

```csharp
UO.AutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-autoselldelay-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoSellDelay
,AutoSellDelay 250
```

<a name="uo-autoselldelay-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyrules)

---

<a name="uo-autosellenabled"></a>
## UO.AutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uoautosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautosellenabled)

<a name="uo-autosellenabled-signatures"></a>
### Signatures C#

```csharp
bool UO.AutoSellEnabled();
void UO.AutoSellEnabled(bool value);
```

<a name="uo-autosellenabled-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — vente automatique.

<a name="uo-autosellenabled-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `bool` | `true` active la politique indiquée ; `false` la désactive. |

Aucun paramètre. → getter.

<a name="uo-autosellenabled-returns"></a>
### Valeur renvoyée

`bool` — La valeur actuelle ; la lecture ne déclenche aucune action. Le setter ne renvoie rien.

Valeur initiale: `false`.

<a name="uo-autosellenabled-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autosellenabled-behavior"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-autosellenabled-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
bool current = UO.AutoSellEnabled();
UO.Print("AutoSellEnabled: " + current);
```

```csharp
UO.AutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.AutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autosellenabled-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoSellEnabled
,AutoSellEnabled true
```

<a name="uo-autosellenabled-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyrules)

---

<a name="uo-autoselllists"></a>
## UO.AutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uoautoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautoselllists)

<a name="uo-autoselllists-signatures"></a>
### Signatures C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoSellLists();
void UO.AutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autoselllists-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — listes de règles de vente.

<a name="uo-autoselllists-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="uo-autoselllists-returns"></a>
### Valeur renvoyée

`GameplayRuleList[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autoselllists-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autoselllists-behavior"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="uo-autoselllists-fields"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Enabled` / `enabled` | `bool` | `true` active la politique indiquée ; `false` la désactive. |


<a name="uo-autoselllists-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
foreach (var list in UO.AutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoSellLists().Length);
```

<a name="uo-autoselllists-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoSellLists
,AutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autoselllists-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyrules)

---

<a name="uo-autosellrules"></a>
## UO.AutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uoautosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uoautosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uoautosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uoautosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uoautosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uoautosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uoautosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uoautosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uoautosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uoautosellrules)

<a name="uo-autosellrules-signatures"></a>
### Signatures C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoSellRules();
void UO.AutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autosellrules-purpose"></a>
### Rôle

Lire sans argument ; modifier avec un argument — règles de vente.

<a name="uo-autosellrules-parameters"></a>
### Paramètres

| Paramètre | Type | Signification |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case. |

Aucun paramètre. → getter.

<a name="uo-autosellrules-returns"></a>
### Valeur renvoyée

`GameplayItemRule[]` — C# utilise un tableau typé : la lecture renvoie une copie distincte, l’écriture remplace tout le tableau. Modifier uniquement l’objet renvoyé ne change pas l’automatisation. Le chat transmet du JSON avec des noms de champs en snake_case.

Valeur initiale: `[]`.

<a name="uo-autosellrules-ownership"></a>
### Portée

Ce paramètre appartient à l’exécution actuelle du script. Un nouveau lancement copie une fois les valeurs indépendantes du moteur/chat, jamais le Profile graphique. Le setter d’un script ne modifie ni l’interface ni les autres scripts en cours. Les objets nommés, types, ensembles d’équipement, listes Ignore et valeurs globales gardent volontairement leur portée partagée documentée.

Une commande isolée du chat modifie le contexte durable du moteur. Les commandes suivantes lisent cette valeur et les nouveaux lancements la copient ; les scripts déjà actifs conservent leurs valeurs. L’automatisation du chat possède son propre contrôleur, actif après le retour de la commande. L’automatisation graphique a des paramètres distincts.

Voir [état d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings).

<a name="uo-autosellrules-behavior"></a>
### Comportement réel

Le contrôleur traite une véritable offre du vendeur reçue du serveur, applique les limites de quantité/prix et envoie la demande d’achat/vente. La lecture n’ouvre aucun commerce. Le délai est planifié après la demande ; ce n’est pas Wait et une échéance existante ne change pas. L’automatisme du script s’arrête à la fin de son exécution ou avec Stop. Gardez l’exécution active pendant les actions voulues ; un script qui configure seulement des règles puis se termine ne laisse aucun contrôleur en arrière-plan.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Les règles de toutes les listes activées (`Enabled=true`) sont appliquées, quelle que soit la liste affichée par l’éditeur graphique. La liste `default` est conservée ; les références orphelines sont récupérées sous forme de listes désactivées.

<a name="uo-autosellrules-fields"></a>
### Champs d’un élément

| C# / JSON | Type | Signification |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de liste ; initialement default. |
| `Name` / `name` | `string` | Libellé affiché, pas un filtre de nom. |
| `Graphic` / `graphic` | `ushort` | Graphique/type exact de l’objet, 0…65535, pas son serial. |
| `Hue` / `hue` | `ushort` | Couleur exacte 0…65535 si AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accepte toutes les couleurs. |
| `Amount` / `amount` | `ushort` | 0 signifie toute la pile disponible ; sinon limite de quantité. Chez un vendeur, elle couvre les lignes correspondantes de cette règle dans une offre. |
| `MaxPrice` / `max_price` | `uint` | Prix unitaire maximal d’une offre du vendeur ; 0 signifie illimité. Inutilisé pour le butin. |
| `MatchName` / `match_name` | `string` | Fragment facultatif du nom, insensible à la casse ; vide accepte tout nom. |
| `Enabled` / `enabled` | `bool` | La règle agit seulement si true et si sa liste a aussi Enabled=true. |


<a name="uo-autosellrules-examples"></a>
### Exemples autonomes

Remplacez les identifiants et noms de démonstration avant l’exécution. Chaque bloc est un fichier `.csx` autonome complet, sans enveloppe cachée.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.AutoSellRules().Length);
```

<a name="uo-autosellrules-chat"></a>
### Dans le chat

Utilisez le préfixe actuel du chat, initialement `,`. Séparez les arguments par des espaces. Une lecture affiche la valeur ; une écriture ne renvoie pas de texte. Bool accepte `true`/`false` ou `1`/`0`. Mettez entre guillemets les chaînes contenant des espaces et l’argument JSON entier. C# et le chat utilisent le même registre natif.

```text
,AutoSellRules
,AutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autosellrules-related"></a>
### Commandes associées

[État d’exécution et paramètres de jeu](FR-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyenabled) · [UO.AutoBuyDelay](FR-UO-Topic-gameplay-settings-Part-2#uoautobuydelay) · [UO.AutoBuyRules](FR-UO-Topic-gameplay-settings-Part-2#uoautobuyrules)
