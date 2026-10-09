# UO.Cast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Demande l'utilisation d'un sort par nom. Exactement un paramètre : spellName, par exemple UO.Cast("Heal"). La cible est sélectionnée séparément : avec la souris en utilisant le réticule apparu ou via WaitTargetObject devant Cast. Accepter une demande ne confirme pas un effet réussi.

## Syntaxe exacte

```text
UO.Cast(spellName:String) -> Integer
```

## Paramètres

- `spellName` — La ligne requise est le nom anglais du sort entre guillemets : "Heal", "Cure", "Greater Heal". Les noms ne sont pas traduits avec l'interface. Le dictionnaire reconnaît également les alias intégrés et les mots orthographiés. Les valeurs numériques ID comprenant la chaîne "29", target, la distance, notoriety, maxZ et l'attente ne sont pas des paramètres de Cast. [Tous les noms et écoles](Spell-Catalog).

## Retour

Integer : 1/TRUE - le client a accepté la demande ; 0/FALSE - le nom n'est pas reconnu ou la demande a été rejetée localement. Vous pouvez écrire IF UO.Cast("Heal") THEN ou comparer avec 1/TRUE. Ce ne sont pas des sorts ID ou des preuves de guérison/dégâts. Un argument manquant ou supplémentaire provoque une erreur. Le commandement ne s'attend pas à viser et à terminer le sort.

## Comportement

- Forme unique : UO.Cast(spellName). Il n’y a pas de deuxième argument ou d’argument ultérieur. La recherche d'une cible, la préparation d'une réponse, l'attente et l'élimination sont effectuées par des commandes distinctes.
- Pour sélectionner manuellement, effacez votre file d'attente CancelWaitTarget précédente, appelez Cast et cliquez sur l'objet souhaité avec votre réticule. Cast lui-même ne vide pas la file d'attente : le script aurait pu la préparer à l'avance.
- Pour une cible automatique, appelez d'abord WaitTargetObject(serial/alias), puis Cast(name). Cet ordre vous permet de répondre à la visée rapide du serveur. Pour les sorts sans portée, ne préparez pas de réponse.
- Le serveur détermine la disponibilité du sort, les ressources, la cible valide, la portée et l'effet. Un résultat positif ne fait que confirmer l'acceptation locale de la demande.
- La file d'attente préparée peut rester sans surveillance en cas de panne du serveur. Supprimez-le CancelWaitTarget après une attente limitée ou un échec local. N'exécutez pas d'autres scripts en parallèle avec target.
- Une demande acceptée met à jour TicksSpell. Cast n'attend pas l'animation, la guérison ou la modification de HP. Le catalogue ID explique le protocole interne, mais ne remplace pas le nom dans l'argument.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. Cast

Rejette la désignation numérique au lieu du nom et appelle CastCore.

Renvoie 1/0 ; les paramètres target ne sont pas enregistrés.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Cast`.

#### 2. ConvertSpellName

Résout le nom/alias dans les livres clients et le dictionnaire intégré.

Le ID interne est utilisé lors de l'envoi.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSpellName`.

#### 3. CastCore

Appelle bridge.Cast et met à jour TicksSpell dès son acceptation.

La file d'attente de la cible ne change pas.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastCore`.

#### 4. Cast

Vérifie ID, connexion et mort, transfère CastSpell vers le flux de jeu.

Accepter une demande ne confirme pas l'effet.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Cast`.

CastAtObject ci-dessous est une fonction personnalisée complète. Il a ses propres paramètres et UO.Cast ne contient qu'un seul nom.


## Exemples

### Cure : sélectionnez la cible avec la souris

```vb
SUB Main()
    # Cure est le seul argument de Cast. Après le lancement, sélectionnez le personnage avec le viseur du jeu. Vérifiez la panne du serveur et le résultat dans le jeu.
    UO.CancelWaitTarget()
    IF UO.Cast("Cure") THEN
        UO.Print("Choose the character with the spell cursor")
    ELSE
        UO.Print("Cure request rejected")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Cure est le seul argument de Cast. Après le lancement, sélectionnez le personnage avec le viseur du jeu. Vérifiez la panne du serveur et le résultat dans le jeu.

### Heal : une cible distincte pour vous-même

```vb
SUB Main()
    UO.CancelWaitTarget()
    TRY
        # La cible est définie par une autre commande avant la demande de diffusion.
        UO.WaitTargetObject("self")
        IF UO.Cast("Heal") THEN
            WAIT(3000)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- self — argument WaitTargetObject ; Heal est le seul argument de Cast. 3000 - trois secondes pour la portée dans cet exemple, ne garantit pas l'achèvement du traitement. Finally supprime la réponse restante même en cas d'échec.

### Fonction complète pour l'allié sélectionné

```vb
SUB Main()
    # Tout d’abord, sélectionnez le personnage que vous allez soigner.
    VAR target = ASC(UO.GetSerial("lasttarget"), 0)
    IF CastAtObject("Greater Heal", target, 4000) THEN
        UO.Print("Request sent; verify healing in the game")
    END IF
END SUB

FUNCTION CastAtObject(spellName, target, cleanupDelayMs)
    IF NOT UO.Connected() OrElse UO.Dead() OrElse target <= 0 OrElse NOT UO.Exists(target) THEN
        RETURN FALSE
    END IF
    VAR accepted = FALSE
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(target)
        accepted = UO.Cast(spellName)
        IF accepted THEN
            WAIT(cleanupDelayMs)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
    RETURN accepted
END FUNCTION
```

**Explication des paramètres et du déroulement:**

- spellName, target, cleanupDelayMs - paramètres de votre fonction CastAtObject, ne surchargeant pas UO.Cast. En interne, Cast n'accepte que spellName. ASC convertit la chaîne ID en nombre ; 4000 - délai de suppression de la file d'attente. TRUE signifie acceptation de la demande et non succès du traitement.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-Cast) · [en](API-UO-Cast-en) · [uk](API-UO-Cast-uk) · [de](API-UO-Cast-de) · [fr](API-UO-Cast-fr) · [it](API-UO-Cast-it) · [es](API-UO-Cast-es) · [zh-tw](API-UO-Cast-zh-tw) · [ja](API-UO-Cast-ja) · [ko](API-UO-Cast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
