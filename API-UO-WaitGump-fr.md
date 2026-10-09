# UO.WaitGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Enregistre une suite ordonnée de réponses uniques aux boutons. Le script continue immédiatement ; une fenêtre absente ne le bloque pas pendant 30 secondes.

## Syntaxe exacte

```text
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
```

## Paramètres

- `triggerId` — Integer ButtonID ou String numérique. Une chaîne peut contenir une suite séparée par | ou des virgules. Les formes à 2..16 arguments acceptent aussi des tableaux et suites imbriquées. Tous les ID sont analysés avant l’enregistrement. Une suite vide, plus de 256 boutons en attente dans le client ou plus de 32 niveaux d’imbrication provoquent une erreur sans enregistrement partiel.
- `Value` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger1` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger2` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger3` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger4` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger5` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger6` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger7` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger8` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger9` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger10` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger11` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger12` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger13` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger14` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger15` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.
- `trigger16` — Élément de suite : Integer ButtonID, String numérique, chaîne séparée par |/virgules ou Array de ces éléments. Traitement de gauche à droite selon les limites de triggerId. Value désigne l’unique paramètre Any, qui accepte aussi un tableau.

## Retour

Unit — aucune valeur renvoyée : ni succès, ni nouvelle valeur, ni confirmation du serveur.

## Comportement

- Exige un vrai bouton Activate portant ce ButtonID ; ignore les changements de page et fenêtres sans correspondance. Les ID suivants ne dépassent pas le premier en attente. Une seule réponse par fenêtre et par réception de disposition. Une disposition reconstruite peut réutiliser le même objet fenêtre.
- Un autre WaitGump du même script prolonge sa suite en attente. Aucun filtre GumpID : utilisez NumGumpButton ou SendGumpSelect pour cibler précisément. ButtonID=0 exige un bouton Activate réel d’ID 0 ; ce n’est pas une fermeture universelle.
- La fin normale d’une procédure conserve ses actions en attente. L’annulation du propriétaire ou Terminate avec son nom les retire ; TerminateAll retire toutes les actions, même celles de procédures terminées. Un changement de monde vide la file. Rien n’est enregistré dans le profil.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. WaitGump

Enregistre une séquence de réponses uniques aux boutons. Le script continue de s'exécuter immédiatement ; l'absence de fenêtre n'entraîne pas de délai 30 d'une seconde.

Formulaires enregistrés :
```text
UO.WaitGump(triggerId:Integer) -> Unit
UO.WaitGump(triggerId:String) -> Unit
UO.WaitGump(Value:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any) -> Unit
UO.WaitGump(trigger1:Any, trigger2:Any, trigger3:Any, trigger4:Any, trigger5:Any, trigger6:Any, trigger7:Any, trigger8:Any, trigger9:Any, trigger10:Any, trigger11:Any, trigger12:Any, trigger13:Any, trigger14:Any, trigger15:Any, trigger16:Any) -> Unit
```

Recherche un vrai bouton Activate avec le ButtonID souhaité ; Les boutons permettant de changer de page et de fenêtre sans le bouton requis sont ignorés. Les ID suivants ne contournent pas le premier en attente. Pour une livraison de balisage - pas plus d'une réponse dans une fenêtre. Le balisage mis à jour peut utiliser le même objet window.

Fragment testé C# :
```csharp
public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                    .Select(value => new InjectionValue(value.Trim())).ToArray();
                CompactWaitGump(chain);
                return;
            }
            WaitGump(NumberConversions.ToInt(triggerId));
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitGump`.

#### 2. WaitGump

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Le prochain WaitGump du même script termine sa séquence en attente. La recherche ne se limite pas à GumpID : pour une sélection précise, utilisez NumGumpButton ou SendGumpSelect. ButtonID=0 ne fonctionnera qu'avec un bouton Activate existant avec ID 0 ; Ce n’est pas une fermeture universelle.

Fragment testé C# :
```csharp
public void WaitGump(int triggerId)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });
            else bridge.WaitGumpSelect(triggerId, 30_000);
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `WaitGump`.

#### 3. ExecuteClientApiCompatibility

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux restant après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

Fragment testé C# :
```csharp
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 4. Register

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux restant après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

Fragment testé C# :
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 5. Register

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux restant après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

Fragment testé C# :
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<int>)WaitGump));
            metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", (Action<string>)WaitGump));
            for (int arity = 2; arity <= 16; arity++)
            {
                int capturedArity = arity;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 6. Register

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux restant après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

Fragment testé C# :
```csharp
                string[] names = Enumerable.Range(1, capturedArity).Select(i => $"trigger{i}").ToArray();
                metadata.Add(new NativeSubrutineDefinition("UO.WaitGump", capturedArity,
                    values =>
                    {
                        CompactWaitGump(values);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `Register`.

#### 7. CompactWaitGump

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux restant après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

Fragment testé C# :
```csharp
private int CompactWaitGump(InjectionValue[] values)
        {
            if (values == null || values.Length == 0)
                throw new NativeSubrutineException("UO.WaitGump requires at least one trigger/button id.");

            if (bridge is IApiGumpAutomation automation)
            {
                var buttons = new List<int>();
                CollectGumpButtons(values, buttons);
                automation.QueueGumpButtons(buttons.ToArray());
                return 1;
            }

            foreach (InjectionValue value in values)
            {
                if (value.Kind == InjectionValueKind.Array)
                {
                    if (CompactWaitGump(value.Array) == 0)
                        return 0;
                    continue;
                }

                if (value.Kind == InjectionValueKind.String
                    && ((value.String ?? string.Empty).Contains('|') || (value.String ?? string.Empty).Contains(',')))
                {
                    InjectionValue[] nested = (value.String ?? string.Empty)
                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)
                        .Select(part => new InjectionValue(part.Trim())).ToArray();
                    if (CompactWaitGump(nested) == 0)
                        return 0;
                    continue;
                }

                int triggerId = NumberConversions.ToInt(value);
                if (bridge.WaitGumpSelect(triggerId, 30_000) == 0)
                    return 0;
            }
            return 1;
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CompactWaitGump`.

#### 8. WaitGumpSelect

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

L'achèvement normal de la procédure évite l'attente. Annuler le propriétaire ou Terminate avec son nom supprime ses attentes ; TerminateAll supprime tout, y compris ceux restant après la fin des procédures. Changer le monde libère la file d’attente. Les attentes ne sont pas enregistrées dans le profil.

Fragment testé C# :
```csharp
public int WaitGumpSelect(int triggerId, int timeoutMs)
        {
            HashSet<Gump> existing = Invoke(() => ServerGumpsUnsafe().ToHashSet());
            DateTime timeout = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty));
                if (sent != 0)
                    return 1;
                if (DateTime.UtcNow >= timeout)
                    break;
                Wait(50);
            }
            while (true);
            Error($"UO.WaitGump: timeout waiting to select button {triggerId}");
            return 0;
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `WaitGumpSelect`.

Unit - ne renvoie rien : ni succès, ni nouvelle valeur, ni confirmation du serveur.


## Exemples

### Une réponse

```vb
# Une réponse
#
# Enregistre une suite ordonnée de réponses uniques aux boutons. Le script continue
# immédiatement ; une fenêtre absente ne le bloque pas pendant 30 secondes.
#
# Unit — aucune valeur renvoyée : ni succès, ni nouvelle valeur, ni confirmation du serveur.

SUB Main()
    # 100 est le ButtonID de réponse. WaitGump l’enregistre avant UseObject ; la poursuite du script
    # ne prouve pas que le serveur a confirmé la réponse.

    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**Explication des paramètres et du déroulement:**

- 100 est le ButtonID de réponse. WaitGump l’enregistre avant UseObject ; la poursuite du script ne prouve pas que le serveur a confirmé la réponse.

### Plusieurs étapes

```vb
# Plusieurs étapes
#
# Enregistre une suite ordonnée de réponses uniques aux boutons. Le script continue
# immédiatement ; une fenêtre absente ne le bloque pas pendant 30 secondes.
#
# Unit — aucune valeur renvoyée : ni succès, ni nouvelle valeur, ni confirmation du serveur.

SUB Main()
    # 7, 22 et 1 sont les ButtonID de formulaires successifs, vérifiés dans cet ordre. Le nombre
    # d’arguments n’est pas un délai ; l’appel enregistre toute la suite.

    UO.WaitGump(7,22,1)
    UO.UseObject('0x40001234')
END SUB
```

**Explication des paramètres et du déroulement:**

- 7, 22 et 1 sont les ButtonID de formulaires successifs, vérifiés dans cet ordre. Le nombre d’arguments n’est pas un délai ; l’appel enregistre toute la suite.

### Annuler les attentes

```vb
# Annuler les attentes
#
# Enregistre une suite ordonnée de réponses uniques aux boutons. Le script continue
# immédiatement ; une fenêtre absente ne le bloque pas pendant 30 secondes.
#
# Unit — aucune valeur renvoyée : ni succès, ni nouvelle valeur, ni confirmation du serveur.

SUB Main()
    # La chaîne 7|22|1 définit la même suite. TerminateAll efface ensuite toutes les actions de gump
    # en attente et arrête toutes les procédures ; son effet est global.

    UO.WaitGump('7|22|1')
    UO.TerminateAll()
END SUB
```

**Explication des paramètres et du déroulement:**

- La chaîne 7|22|1 définit la même suite. TerminateAll efface ensuite toutes les actions de gump en attente et arrête toutes les procédures ; son effet est global.

---

[ru](API-UO-WaitGump) · [en](API-UO-WaitGump-en) · [uk](API-UO-WaitGump-uk) · [de](API-UO-WaitGump-de) · [fr](API-UO-WaitGump-fr) · [it](API-UO-WaitGump-it) · [es](API-UO-WaitGump-es) · [zh-tw](API-UO-WaitGump-zh-tw) · [ja](API-UO-WaitGump-ja) · [ko](API-UO-WaitGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
