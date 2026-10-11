[Українська](API-UO-Buy) · [Русский](RU-API-UO-Buy) · [English](EN-API-UO-Buy) · [Deutsch](DE-API-UO-Buy) · [Français](FR-API-UO-Buy) · [Italiano](IT-API-UO-Buy) · [Español](ES-API-UO-Buy) · [繁體中文](ZH-TW-API-UO-Buy) · [日本語](JA-API-UO-Buy) · [한국어](KO-API-UO-Buy)

# UO.Buy

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

## Signatures C#

```csharp
void UO.Buy(object? arg0);
void UO.Buy(object? arg0, object? arg1);
void UO.Buy(object? arg0, object? arg1, object? arg2);
void UO.Buy(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.Buy(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Crée, met à jour ou supprime une règle d'achat automatique dans la liste principale par défaut du profil Bad Newbie actuel. La commande configure le traitement futur de l'offre du vendeur NPC ; ne dit pas acheter/vendre, n'ouvre pas de magasin et ne confirme pas la transaction. Procédure complète : [listes des magasins](FR-Shop-Lists).

## Paramètres

- `type` - Produit graphique 0..65535 : par exemple 0x0F7A - Black Pearl, 0x0F51 - poignard. Ce n'est pas le serial du vendeur/objet ni le body du personnage. Un nombre négatif ou un nombre supérieur à 65535 est rejeté. Ici, 0xFFFF est un graphic spécifique, pas un masque de tous les biens.
- `color` — Teinte du produit : nombre négatif ou 0xFFFF — n'importe lequel ; 0 - uniquement les articles non peints. Pour un hue précis, utilisez 0..65534. N'utilisez pas de couleurs en dehors de cette plage : une valeur positive est convertie en ushort. La valeur par défaut est 1.
- `quantity` — Le nombre d'UNITÉS de marchandises par offre de magasin reçue, pas le nombre de piles ni le solde souhaité dans le sac à dos. Le positif est limité à 65535. 0/negative supprime la règle de correspondance type+couleur de la valeur par défaut ; il ne s’agit pas de « la quantité totale ». La valeur par défaut est 1.
- `maxPrice` — Prix maximum d'UNE unité, pas de la totalité de la transaction. 0/négatif – pas de prix plafond. Les produits dont le prix dépasse la limite positive sont autorisés. Le prix n'est ni échangé ni modifié sur le serveur. La valeur par défaut est 0.
- `name` — Sous-chaîne du nom du PRODUIT, insensible à la casse ; les espaces de bord sont supprimés, ligne vide - pas de filtre. Il ne s'agit pas du nom du vendeur ni du nom de l'annonce. Par exemple, "Black Pearl" vérifie le texte de l'emplacement du magasin si le serveur a envoyé exactement ce nom. La valeur par défaut est une chaîne vide.

## Valeur de retour

void - aucune valeur. Appel sur une ligne séparée, sans résultat var = et sans if. La fin de l'appel signifie la fin de la configuration et non une transaction réussie. S'il n'y a pas de profil ou graphic invalide, la règle n'est pas créée ; Il n’y a pas de résultat numérique de l’erreur. Vérifiez la transaction réelle par le contenu du sac à dos, l'or et la réponse du serveur.

## Comportement

- Buy accepte les arguments 1 à 5 ; manquant à droite color=-1, quantité=1, maxPrice=0, name="".
- La clé de règle est graphic et le masque hue par défaut. L'appel répété remplace la quantité et les autres champs de cette règle ; il n’ajoute pas de limite supplémentaire à la précédente. Sans prix/nom, les restrictions précédentes sur ces champs sont supprimées.
- Règle nouvelle/mise à jour Enabled=true. Le commutateur général d'achat/vente est défini en fonction de la présence de règles et le profil est enregistré. La liste par défaut désactivée elle-même n'est pas automatiquement activée : le mode général et la liste doivent être activés dans les paramètres. Les autres listes nommées ne sont pas modifiées.
- Le traitement commence lorsqu'une liste de marchandises arrive. La limite est dépensée au total sur les lignes correspondant à une règle. Pour chaque position, la première règle activée correspondante est utilisée. La réouverture du magasin donne une nouvelle offre et une nouvelle limite tant que la règle est active.
- Fonctionne pleinement avec Bad Newbie ; dans Classic, cette automatisation est désactivée. Ne remplacez pas le nom NPC ou le nom de la liste enregistrée dans les paramètres. [AutoBuyEx](FR-API-UO-AutoBuyEx) ajoute des filtres prix/nom lors de l'achat ; [ClearShopList](FR-API-UO-ClearShopList) réinitialise entièrement les deux automatisations.

## Scripts C# autonomes

Chaque exemple peut être enregistré dans un fichier séparé `.csx` et exécuté dans IDE. Les fonctions d'objet `UO` et d'attente fournissent l'hôte de la session de jeu en cours. Remplacez les noms, coordonnées et adresses de la démo serial par les vôtres.

### 1. Préparer l'achat d'une unité de réactif - script direct

**Paramètres et déroulement de l’exécution :**

- Réactif 0x0F7A - graphic, pas ID NPC. Quantité - 1 ; couleur - n'importe laquelle. Aucun prix plafond n’est spécifié dans ce formulaire. Le script lui-même ne dit rien et n'ouvre pas la boutique. La règle continue de s'appliquer aux phrases suivantes jusqu'à ce que vous la modifiiez/désactiviez.

```csharp
UO.Buy(0x0F7A);
```

### 2. Configurer un approvisionnement en réactifs pour une offre de magasin - fonction de script

**Paramètres et déroulement de l’exécution :**

- 20 - réponse maximale dans un magasin, et non « amener la quantité à 20 ». 5 — prix unitaire, « Black Pearl » — sous-chaîne du nom du produit. Si le serveur appelle le réactif différemment, changez le filtre ou passez "". Le manque de biens, d'argent et les règles du serveur déterminent le résultat.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl");
    return null;
}
```

### 3. Supprimer les règles sélectionnées sans réinitialiser les autres listes - classe de script

**Paramètres et déroulement de l’exécution :**

- L'assistant accepte graphic. Seules les règles par défaut avec AnyHue sont supprimées ; les règles individuelles hue=0 sont conservées. Cela n'annule pas une transaction déjà envoyée au serveur. Pour supprimer une couleur exacte, transmettez le même hue avec lequel la règle a été créée.

## Listes Shop / Listes d'achat et de vente

[Listes Shop / Listes d'achat et de vente](FR-Shop-Lists)

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.Buy(itemType, -1, 0);
    }
}
```
