# UO.TicksUse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la marque enregistrée TicksUse.

## Syntaxe exacte

```text
UO.TicksUse() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer — marque UO.Timer en dixièmes de seconde à partir du début de runtime. 0 - la marque n'a pas encore été posée ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ou l’heure du calendrier.

## Comportement

- Renvoie le champ ticksUse. Il est mis à jour par UseObject ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.
- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différents runtime.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. TicksUse

Lit la marque enregistrée TicksUse.

Renvoie le champ ticksUse. Il est mis à jour par UseObject ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TicksUse`.

#### 2. Timer

Renvoie le champ ticksUse. Il est mis à jour par UseObject ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.

Integer — marque UO.Timer en dixièmes de seconde à partir du début de runtime. 0 - la marque n'a pas encore été posée ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ou l’heure du calendrier.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Timer`.

UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différents runtime.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit la marque enregistrée TicksUse.
#
# Integer — marque UO.Timer en dixièmes de seconde à partir du début de runtime. 0 - pas encore marqué
# fixé ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ni un calendrier
# le temps.

Sub Main()
    # Lit la marque enregistrée TicksUse.

    # Lit la marque enregistrée TicksUse.
    Dim stamp = UO.TicksUse()
    UO.Print(stamp)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit la marque enregistrée TicksUse.

### Option explicite

```vb
# Option explicite
#
# Lit la marque enregistrée TicksUse.
#
# Integer — marque UO.Timer en dixièmes de seconde à partir du début de runtime. 0 - pas encore marqué
# fixé ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ni un calendrier
# le temps.

Sub Main()
    # Renvoie le champ ticksUse. Il est mis à jour par UseObject ; ce n'est pas une surveillance automatique de tout le monde
    # actions manuelles/serveur. La commande elle-même ne modifie pas la marque.

    # Renvoie le champ ticksUse. Il est mis à jour par UseObject ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.
    Dim stamp = UO.TicksUse()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Explication des paramètres et du déroulement:**

- Renvoie le champ ticksUse. Il est mis à jour par UseObject ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit la marque enregistrée TicksUse.
#
# Integer — marque UO.Timer en dixièmes de seconde à partir du début de runtime. 0 - pas encore marqué
# fixé ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ni un calendrier
# le temps.

Sub Main()
    # UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Il n'y a aucune marque entre les différents runtime
    # sont comparés.

    # UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différents runtime.
    Dim before = UO.TicksUse()
    UO.Wait(250)
    Dim after = UO.TicksUse()
    UO.Print(before = after)
End Sub
```

**Explication des paramètres et du déroulement:**

- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différents runtime.

---

[ru](API-UO-TicksUse) · [en](API-UO-TicksUse-en) · [uk](API-UO-TicksUse-uk) · [de](API-UO-TicksUse-de) · [fr](API-UO-TicksUse-fr) · [it](API-UO-TicksUse-it) · [es](API-UO-TicksUse-es) · [zh-tw](API-UO-TicksUse-zh-tw) · [ja](API-UO-TicksUse-ja) · [ko](API-UO-TicksUse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
