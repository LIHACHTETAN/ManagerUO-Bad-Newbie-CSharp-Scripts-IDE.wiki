# UO.SkillVal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la valeur de la compétence legacy ou son mode/augmentation.

## Syntaxe exacte

```text
UO.SkillVal(skill:Any, variant:Any) -> Integer
UO.SkillVal(skillName:String) -> Integer
```

## Paramètres

- `variant` — Integer en option : 0 - valeur efficace (par défaut), 1 - valeur de base, 2 - augmentation de la valeur de base à partir de la première lecture de cette compétence en runtime, 3 - mode blocage.
- `skillName` — Nom du dictionnaire runtime skillNameToSkillId, par exemple "Mining". La casse est ignorée, mais les espaces ne sont pas supprimés et les caractères _ ne sont pas remplacés. Le texte numérique n’est pas un indice dans cette fonction legacy ; un nom inconnu produit un message et 0.
- `skill` — Nom du dictionnaire runtime skillNameToSkillId, par exemple "Mining". La casse est ignorée, mais les espaces ne sont pas supprimés et les caractères _ ne sont pas remplacés. Le texte numérique n’est pas un indice dans cette fonction legacy ; un nom inconnu produit un message et 0.

## Retour

Integer : les variantes 0/1/2 utilisent des dixièmes de point (951 = 95.1) ; la variante 3 donne le verrouillage 0/1/2, ou -1 sans personnage/compétence. Nom ou variante inconnu : 0. La variante 2 peut être négative si la base devient inférieure au baseline conservé du runtime, y compris sans personnage lorsque base=0. Ce n’est pas un Boolean.

## Comportement

- Avant de choisir variant, SkillBaseVal est pris et, si la compétence est lue pour la première fois, baseline est enregistré. Par conséquent, même la lecture de variant=0/1/3 définit le point de départ de la croissance future variant=2.
- Un variant non valide affiche un message et donne 0, mais baseline a peut-être déjà été créé. Les valeurs GetSkillValue/GetSkillCurrentValue sont mesurées avec des lunettes Decimal et ont une échelle différente.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. SkillVal

Lit la valeur de la compétence legacy ou son mode/augmentation.

Avant de choisir variant, SkillBaseVal est pris et, si la compétence est lue pour la première fois, baseline est enregistré. Par conséquent, même la lecture de variant=0/1/3 définit le point de départ de la croissance future variant=2.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `SkillVal`.

#### 2. ConvertSkillName

Avant de choisir variant, SkillBaseVal est pris et, si la compétence est lue pour la première fois, baseline est enregistré. Par conséquent, même la lecture de variant=0/1/3 définit le point de départ de la croissance future variant=2.

Un variant non valide affiche un message et donne 0, mais baseline a peut-être déjà été créé. Les valeurs GetSkillValue/GetSkillCurrentValue sont mesurées avec des lunettes Decimal et ont une échelle différente.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ConvertSkillName`.

#### 3. SkillVal

Un variant non valide affiche un message et donne 0, mais baseline a peut-être déjà été créé. Les valeurs GetSkillValue/GetSkillCurrentValue sont mesurées avec des lunettes Decimal et ont une échelle différente.

Integer : les variantes 0/1/2 utilisent des dixièmes de point (951 = 95.1) ; la variante 3 donne le verrouillage 0/1/2, ou -1 sans personnage/compétence. Nom ou variante inconnu : 0. La variante 2 peut être négative si la base devient inférieure au baseline conservé du runtime, y compris sans personnage lorsque base=0. Ce n’est pas un Boolean.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SkillVal`.

#### 4. SkillBaseVal

Un variant non valide affiche un message et donne 0, mais baseline a peut-être déjà été créé. Les valeurs GetSkillValue/GetSkillCurrentValue sont mesurées avec des lunettes Decimal et ont une échelle différente.

Integer : les variantes 0/1/2 utilisent des dixièmes de point (951 = 95.1) ; la variante 3 donne le verrouillage 0/1/2, ou -1 sans personnage/compétence. Nom ou variante inconnu : 0. La variante 2 peut être négative si la base devient inférieure au baseline conservé du runtime, y compris sans personnage lorsque base=0. Ce n’est pas un Boolean.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SkillBaseVal`.

#### 5. SkillLockVal

Nom du dictionnaire runtime skillNameToSkillId, par exemple "Mining". La casse est ignorée, mais les espaces ne sont pas supprimés et les caractères _ ne sont pas remplacés. Le texte numérique n’est pas un indice dans cette fonction legacy ; un nom inconnu produit un message et 0.

Integer : les variantes 0/1/2 utilisent des dixièmes de point (951 = 95.1) ; la variante 3 donne le verrouillage 0/1/2, ou -1 sans personnage/compétence. Nom ou variante inconnu : 0. La variante 2 peut être négative si la base devient inférieure au baseline conservé du runtime, y compris sans personnage lorsque base=0. Ce n’est pas un Boolean.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `SkillLockVal`.

Integer : les variantes 0/1/2 utilisent des dixièmes de point (951 = 95.1) ; la variante 3 donne le verrouillage 0/1/2, ou -1 sans personnage/compétence. Nom ou variante inconnu : 0. La variante 2 peut être négative si la base devient inférieure au baseline conservé du runtime, y compris sans personnage lorsque base=0. Ce n’est pas un Boolean.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit la valeur de la compétence legacy ou son mode/augmentation.
#
# Integer : options 0/1/2 - dixièmes entiers de point de compétence (951 signifie 95.1) ; option 3 - 0/1/2
# (croissance/diminution/blocage). La compétence/option inconnue donne 0, donc ce n'est pas Boolean.

Sub Main()
    # Lit la valeur de la compétence legacy ou son mode/augmentation.

    # Lit la valeur de la compétence legacy ou son mode/augmentation.
    UO.Print(UO.SkillVal("Mining"))
    UO.Print(UO.SkillVal("Mining", 1))
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit la valeur de la compétence legacy ou son mode/augmentation.

### Option explicite

```vb
# Option explicite
#
# Lit la valeur de la compétence legacy ou son mode/augmentation.
#
# Integer : options 0/1/2 - dixièmes entiers de point de compétence (951 signifie 95.1) ; option 3 - 0/1/2
# (croissance/diminution/blocage). La compétence/option inconnue donne 0, donc ce n'est pas Boolean.

Sub Main()
    # Avant de choisir variant, prenez SkillBaseVal et, si la compétence est lue pour la première fois, enregistrez
    # baseline. Par conséquent, même la lecture de variant=0/1/3 définit le point de départ de la croissance future.
    # variant=2.

    # Avant de choisir variant, SkillBaseVal est pris et, si la compétence est lue pour la première fois, baseline est enregistré. Par conséquent, même la lecture de variant=0/1/3 définit le point de départ de la croissance future variant=2.
    Dim baseline = UO.SkillVal("Mining", 2)
    UO.Wait(1000)
    UO.Print(UO.SkillVal("Mining", 2) - baseline)
End Sub
```

**Explication des paramètres et du déroulement:**

- Avant de choisir variant, SkillBaseVal est pris et, si la compétence est lue pour la première fois, baseline est enregistré. Par conséquent, même la lecture de variant=0/1/3 définit le point de départ de la croissance future variant=2.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit la valeur de la compétence legacy ou son mode/augmentation.
#
# Integer : options 0/1/2 - dixièmes entiers de point de compétence (951 signifie 95.1) ; option 3 - 0/1/2
# (croissance/diminution/blocage). La compétence/option inconnue donne 0, donc ce n'est pas Boolean.

Sub Main()
    # Un variant non valide affiche un message et donne 0, mais baseline a peut-être déjà été créé. Valeurs
    # Les GetSkillValue/GetSkillCurrentValue sont mesurés avec des lunettes Decimal et ont une échelle différente.

    # Un variant non valide affiche un message et donne 0, mais baseline a peut-être déjà été créé. Les valeurs GetSkillValue/GetSkillCurrentValue sont mesurées avec des lunettes Decimal et ont une échelle différente.
    Dim lockMode = UO.SkillVal("Mining", 3)
    If lockMode = 2 Then
        UO.Print("Skill locked")
    End If
End Sub
```

**Explication des paramètres et du déroulement:**

- Un variant non valide affiche un message et donne 0, mais baseline a peut-être déjà été créé. Les valeurs GetSkillValue/GetSkillCurrentValue sont mesurées avec des lunettes Decimal et ont une échelle différente.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-SkillVal) · [en](API-UO-SkillVal-en) · [uk](API-UO-SkillVal-uk) · [de](API-UO-SkillVal-de) · [fr](API-UO-SkillVal-fr) · [it](API-UO-SkillVal-it) · [es](API-UO-SkillVal-es) · [zh-tw](API-UO-SkillVal-zh-tw) · [ja](API-UO-SkillVal-ja) · [ko](API-UO-SkillVal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
