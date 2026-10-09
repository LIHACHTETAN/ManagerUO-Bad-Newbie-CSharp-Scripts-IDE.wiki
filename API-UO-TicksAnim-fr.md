# UO.TicksAnim

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit la marque enregistrée TicksAnim.

## Syntaxe exacte

```text
UO.TicksAnim() -> Integer
```

## Paramètres

Aucun paramètre.

## Retour

Integer — marque UO.Timer en dixièmes de seconde à partir du début de runtime. 0 - la marque n'a pas encore été posée ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ou l’heure du calendrier.

## Comportement

- Renvoie le champ ticksAnim. Il est mis à jour par Morph ou le résultat non nul de Move ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.
- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différents runtime.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. TicksAnim

Lit la marque enregistrée TicksAnim.

Renvoie le champ ticksAnim. Il est mis à jour par Morph ou le résultat non nul de Move ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `TicksAnim`.

#### 2. Timer

Renvoie le champ ticksAnim. Il est mis à jour par Morph ou le résultat non nul de Move ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.

Integer — marque UO.Timer en dixièmes de seconde à partir du début de runtime. 0 - la marque n'a pas encore été posée ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ou l’heure du calendrier.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Timer`.

UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différents runtime.


## Exemples

### Appel direct

```vb
# Appel direct
#
# Lit la marque enregistrée TicksAnim.
#
# Integer — marque UO.Timer en dixièmes de seconde à partir du début de runtime. 0 - pas encore marqué
# fixé ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ni un calendrier
# le temps.

Sub Main()
    # Lit la marque enregistrée TicksAnim.

    # Lit la marque enregistrée TicksAnim.
    Dim stamp = UO.TicksAnim()
    UO.Print(stamp)
End Sub
```

**Explication des paramètres et du déroulement:**

- Lit la marque enregistrée TicksAnim.

### Option explicite

```vb
# Option explicite
#
# Lit la marque enregistrée TicksAnim.
#
# Integer — marque UO.Timer en dixièmes de seconde à partir du début de runtime. 0 - pas encore marqué
# fixé ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ni un calendrier
# le temps.

Sub Main()
    # Renvoie le champ ticksAnim. Il est mis à jour par Morph ou le résultat non nul de Move ; ce n'est pas
    # surveillance automatique de toutes les actions manuelles/serveur. La commande elle-même ne modifie pas la marque.

    # Renvoie le champ ticksAnim. Il est mis à jour par Morph ou le résultat non nul de Move ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.
    Dim stamp = UO.TicksAnim()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Explication des paramètres et du déroulement:**

- Renvoie le champ ticksAnim. Il est mis à jour par Morph ou le résultat non nul de Move ; il ne s'agit pas d'une observation automatique de toutes les activités manuelles/serveurs. La commande elle-même ne modifie pas la marque.

### Fonction d'assistance complète

```vb
# Fonction d'assistance complète
#
# Lit la marque enregistrée TicksAnim.
#
# Integer — marque UO.Timer en dixièmes de seconde à partir du début de runtime. 0 - pas encore marqué
# fixé ou l'événement s'est produit dans le premier dixième de seconde ; ce ne sont pas des millisecondes ni un calendrier
# le temps.

Sub Main()
    # UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Il n'y a aucune marque entre les différents runtime
    # sont comparés.

    # UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différents runtime.
    Dim before = UO.TicksAnim()
    UO.Wait(250)
    Dim after = UO.TicksAnim()
    UO.Print(before = after)
End Sub
```

**Explication des paramètres et du déroulement:**

- UO.Timer() - la marque calcule l'âge en dixièmes de seconde. Les marques ne sont pas comparées entre les différents runtime.

---

[ru](API-UO-TicksAnim) · [en](API-UO-TicksAnim-en) · [uk](API-UO-TicksAnim-uk) · [de](API-UO-TicksAnim-de) · [fr](API-UO-TicksAnim-fr) · [it](API-UO-TicksAnim-it) · [es](API-UO-TicksAnim-es) · [zh-tw](API-UO-TicksAnim-zh-tw) · [ja](API-UO-TicksAnim-ja) · [ko](API-UO-TicksAnim-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
