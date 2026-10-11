[Українська](Age-of-Power-Console-Commands) · [Русский](RU-Age-of-Power-Console-Commands) · [English](EN-Age-of-Power-Console-Commands) · [Deutsch](DE-Age-of-Power-Console-Commands) · [Français](FR-Age-of-Power-Console-Commands) · [Italiano](IT-Age-of-Power-Console-Commands) · [Español](ES-Age-of-Power-Console-Commands) · [繁體中文](ZH-TW-Age-of-Power-Console-Commands) · [日本語](JA-Age-of-Power-Console-Commands) · [한국어](KO-Age-of-Power-Console-Commands)

# Age of Power - console player teams

[Age of Power](EN-Age-of-Power) · [Sources](EN-Age-of-Power-Sources)

[What are these commands](#what-are-these-commands) · [Simple commands](#simple-commands) · [Traders](#merchants) · [General commands](#general-commands) · [Communication](#communication) · [Crafting](#craft) · [Character and skills](#character-and-skills) · [Prison and Stats](#prison-and-stats) · [Animal Management](#animal-management) · [House Management](#home-management) · [Ship Management](#ship-control) · [Bank Account](#bank-account) · [Guild](#guild) · [Other Commands character](#other-character-commands)


> The list is normalized for copying and does not describe the internal implementation of the server.

## What are these commands?

Commands Age of Power are phrases that the character says in the game. ClassicUO sends them to the server as a regular speech packet, and the server decides whether the line is a command or regular speech. They are not included in Runtime API C# Scripts IDE and should not be added to the [Runtime API Manual](EN-Runtime-API-Manual).

In the original list, the typographic character `‘` is used as a prefix. For copying, the usual ASCII-apostrophe `'` is used here.

### Manual entry

Open the game input line, write the entire command and press `Enter`:

```text
'pc status
```


Use `UO.Say` to ensure that the line is sent to the server as speech:




## Simple commands

| Command/phrase | Destination |
| --- | --- |
| `bank` | Near the banker he opens a personal bank safe. |
| `guards` | In the city Guard Zone calls a guard against Murderer and Criminal. |

## Merchants

Replace `<имя>` with the exact name of the NPC merchant.

| Command/phrase | Purpose and conditions |
| --- | --- |
| `<имя> buy` | Open a list of NPC products nearby. |
| `<имя> sell` | Show things from the backpack that NPC is ready to buy. |
| `<имя> balance` | Find out the financial status of your own merchant. |
| `<имя> gold` | Take earned gold from your own merchant. |
| `<имя> deed` | Remove your own merchant; the requirement 40 000 gold is specified in the bank account, and the unsold items are moved to the bank. |
| `'pc allprice` | Set a price for all items in the bag. |

## General commands

| Team | Destination |
| --- | --- |
| `'time` | Show current time. |
| `'name` | Show name. |
| `'where` | Show the character's current coordinates. |
| `'changepack` | Change the main backpack; the new backpack must be in the current one. |
| `'rstats <radius>` | Show the number of things in a given radius. |
| `'allnames` | The command is present in the list, but its description is not indicated there. |
| `'resend` | Refresh screen; in the help it is recommended for texture display errors. |

## Communication

| Command/prefix | Destination |
| --- | --- |
| `! <текст>` | Yell: scream. Range - `SumStat / 10` steps. |
| `; <текст>` | Whisper: whisper. Range - several steps or `SumStat / 100`. |
| `'asay <текст>` | Message to all members of allied guilds. |
| `'gsay <текст>` | Message to members of your guild who are online. |
| `'rsay <текст>` | A message to members of one's own race; hobbits, elves, dwarves, drow, vampires and orcs are listed. |

## Craft

| Team | Destination |
| --- | --- |
| `'pc craft <число>` | After a successful attempt, repeat the production of the selected item the specified number of times. |
| `'craftcreate 0` | Destroy created things; the description defines this as a resource saving mode when training. |
| `'craftcreate 1` | Leave created things again. |
| `'pc craft pack` | Select a bag to store the created items. Limit - 241 item per bag. |

## Character and skills

| Team | Destination |
| --- | --- |
| `'pc heal self` | Treat yourself with bandages. |
| `'pc heal lt` | Treat with last target bandages. |
| `'pc quaf <тип>` | Drink the indicated type of potion. Available types: `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana`, `lsd`. The command is entered exactly as `quaf`, and the type of poison is entered as `posion`. |
| `'pc follow start` | Choose a goal to follow; a repeated call stops following. |
| `'pc recharge on` / `'pc recharge off` | Enable or disable rune recharge mode for Mark. the indicated chance is 30%. |
| `'pc repeat on` / `'pc repeat off` | Enable or disable auto-repeat resource extraction. |
| `'pc autoarm on` / `'pc autoarm off` | Enable or disable automatic equipping of weapons after `pc heal` and `pc quaf`. |
| `'pc mine <направление>` | Mine ore in the selected direction relative to the character. The list is written as `center\|n\|s\|e\|w\|ne\|se\|sw\|ne`; repeat `ne` is retained because option `nw` is not specified. |
| `'pc <skill>` | Use the skill by its full name or specified abbreviation from the following table. |

### Skill names and abbreviations

| Skill | Valid options |
| --- | --- |
| Anatomy | `ANATOMY`, `ANAT` |
| Animal Lore | `ANIMALLORE`, `ANLORE`, `ANL` |
| Animal Taming | `TAMING`, `TAME` |
| Arms Lore | `ARMSLORE`, `ARLORE`, `ARL` |
| Begging | `BEGGING`, `BEG` |
| Blacksmithing | `BLACKSMITHING`, `BLACKSMITH`, `BS` |
| Cartography | `CARTOGRAPHY`, `CT`, `CART` |
| Detecting Hidden | `DETECTINGHIDDEN`, `DETECTH`, `DH` |
| Enticement | `ENTICEMENT`, `ENT` |
| Evaluating Intelligence | `EVALUATINGINTEL`, `EVALINT`, `EI` |
| Forensic Evaluation | `FORENSICS`, `FR` |
| Hiding | `HIDING`, `HIDE` |
| Inscription | `INSCRIPTION`, `INSCRIPT`, `INSCR` |
| Item Identification | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Taste Identification | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## Prison and stats

| Command/phrase | Destination |
| --- | --- |
| `jail time left` | While in prison, show the remaining time in seconds. |
| `i want to be weakened` | Reduce Strength by one near the blue humanoid NPC. **Important:** the page prints the option `weaked`, and in the description - `weakened`; The exact version accepted by the server should be checked in the game. |
| `i want to be slower` | Decrease Dexterity by one near the appropriate NPC. |
| `i want to be stupid` | Decrease Intelligence by one near the appropriate NPC. |
| `i want to lock my <str\|dex\|int>` | Block the growth of the selected stat. |
| `i want to unlock my <str\|dex\|int>` | Unlock the growth of the selected stat. |

The server may process multiple retries of the downgrade command with a delay. Don't repeat it blindly: there is a warning that five repetitions can reduce the stat by five units.

## Animal management

Replace `<имя>` with your pet's name.

| Phrase | Destination |
| --- | --- |
| `<имя> come` | Call your pet. |
| `<имя> kill` | Order an attack on the selected target. |
| `<имя> follow` | Order to follow the owner. |
| `<имя> stop` | Stop the pet. |
| `<имя> release` | Release the pet. |
| `<имя> transfer` | Transfer your pet to another owner through target. |

## Home management

Say phrases inside your home and select the desired object from the target that appears.

| Phrase | Destination |
| --- | --- |
| `I wish to lock this down` | Secure the item in the house. |
| `I wish to secure this` | Make the container accessible only to the owner and friends. |
| `I wish to release this` | Unpin or secure. |
| `I wish to remove this` | Delete the selected item in the house according to server rules. |

## Ship control

| Phrase | Destination |
| --- | --- |
| `Forward` | Start moving forward. |
| `Backward` | Start moving backwards. |
| `Turn left` | Turn left. |
| `Turn right` | Turn right. |
| `Turn around` | Turn around 180 degrees. |
| `One left` | Move one cell to the left. |
| `One right` | Move one cell to the right. |
| `Drop anchor` | Drop anchor and stop. |
| `Raise anchor` | Raise the anchor. |
| `Convert to deed` | Roll the ship to deed. |

## Bank account

These teams work near the banker.

| Team | Purpose and conditions |
| --- | --- |
| `'bank add` | Choose gold and deposit it into your bank account; the fee indicated is 1%. |
| `'bank withdraw` | Withdraw gold from the account; the fee indicated is 4%. |
| `'bank balance` | Show account balance. |
| `'bank bill <число>` | Create a check for the specified amount; The price indicated is 250 gold. |

## Guild

Teams work near the guild stone.

| Team | Purpose and conditions |
| --- | --- |
| `'guild cloak 1` | Buy a regular guild cloak; the price indicated is 1 000 gold, 50% - to the treasury. |
| `'guild cloak 2` | Buy cloak with `+5` physical defense and `+5` to all magic resist; the price indicated is 10 000 gold, 50% - to the treasury. |
| `'guild cloak 3` | Has the same properties and price as option 2. |
| `'guild cloak 4` | Buy cloak with `+9` physical defense and `+9` to all magic resist; the price indicated is 100 000 gold, 50% - to the treasury. |
| `'guild cloak 5` | Has the same properties and price as option 2. |
| `'guild pay` | Pay guild tax. |
| `'guild pay 0` | Pay off all debt. |
| `'guild pay <число>` | Pay the specified amount. |
| `'guild balance` | Show the state of the guild treasury. |

### Only for Guild Master

| Team | Purpose and conditions |
| --- | --- |
| `'guild tax` | Remove the established tax from all participants. |
| `'guild tax <число>` | Set a tax for all participants. |
| `'guild tax <число> <serial>` | Set a tax for a specific character. |
| `'guild showtax` | Show debt table. |
| `'guild withdraw <число>` | Withdraw money from the treasury by check. Minimum - 1 000 gold; the cost of the check is 250 gold. |

## Other character commands

| Team | Destination |
| --- | --- |
| `'pc status` | Show karma, fame, kills, satiety and magic resistance. |
| `'pc net` | Open a set of settings for displaying server messages and objects. |
| `'pc net all on` / `'pc net all off` | Enable or disable all system messages. |
| `'pc norrobe on` / `'pc norrobe off` | Enable or disable resurrection in resurrection robe. The spelling `norrobe` was retained without correction. |
| `'pc lock <пароль>` | Block a character's access to the bank. The password cannot be published or stored in the Wiki/script. |
| `'pc unlock <пароль>` | Unblock access to the bank. The password cannot be published or stored in the Wiki/script. |

See also: [Age of Power](EN-Age-of-Power), [Quests](EN-Age-of-Power-Quests), [Crafting and Resources](EN-Age-of-Power-Crafting), [Safety and Rules](EN-Security-and-Server-Rules).

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [API](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes)
