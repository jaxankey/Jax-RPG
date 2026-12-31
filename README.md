
# Overview
This is a traditional pen-paper role playing system, with a narrator describing situations while players choose what to do, rolling dice to determine outcomes. The goals are:
1. Simple, flexible turn-based strategy and action economy.
2. Simple character sheet, including inherent abilities and acquired traits, skills, and items. 
3. Improve by doing: Attempting actions eventually reduces the difficulty of those actions.

# Abbreviations
## General Abbreviations

|        | Name             | Description                                                                        |
| :----- | :--------------- | :--------------------------------------------------------------------------------- |
| **DC** | Difficulty Class | Number representing the difficulty of an action                                    |
| **CC** | Combat Class     | Bonus added to combat rolls                                                        |
| **SP** | Success Points   | By how much one succeeds (or fails) a difficult action                             |
| **DT** | Damage Threshold | Used to convert success points into damage                                         |
| **E**  | Energy Points    | Used to perform actions, recharging in seconds                                     |
| **V**  | Vitality Points  | Used to perform actions, recharging in hours, including health (H) and ability (A) |
| **H**  | Health           | Vitality that also represents overall health                                       |
| **A**  | Ability          | Vitality solely meant for performing actions                                       |
| **PC** | Player Character | A character that is controlled by a player                                         |
## Character Traits

|       | Trait        | Description                                                |
| :---- | :----------- | :--------------------------------------------------------- |
| **L** | Logic        | Problem solving, intelligence                              |
| **W** | Wisdom       | Intuition, ideas, life experience                          |
| **S** | Senses       | Attunement to senses and surroundings                      |
| **K** | Kinship      | Empathy, caring, and / or the ability to understand people |
| **C** | Constitution | Endurance, physical will power                             |
| **P** | Power        | Physical power and strength                                |
| **D** | Dexterity    | Ability to move one's body quickly and accurately          |
| **F** | Finesse      | Coordination and fine-motor skills                         |
| **I** | Initiative   | Inherent drive, motivation, ability to spring to action    |

# **Default Mechanics**
## Energy and Vitality
Characters nominally have 12 "vitality" points (V), comprising 8 "health" (H) and 4 "ability" (A) points. These can be spent to perform [[#Difficult Actions]], and regenerate over hours with [[#Rest]]. Health is removed when receiving [[#Damage]], with zero corresponding to "unconscious" and below negative 8 corresponding to "dead". Characters also have up to 4 "energy" (E) to spend on difficult actions, but these refill on the scale of seconds, e.g., at the start of each turn during [[#Rounds]].
## Difficult Actions
Some actions are difficult and require dice to determine the outcome. Difficulty is specified by "difficulty class" DC*n*, where *n* is a number that is higher for more difficult actions. Players may ask the narrator the DC before proceeding, but the narrator should only state what is knowable by the player's character. Choosing not to roll is the same as rolling zero.
### Action types (determined by the narrator)
1. **Normal action:** These generally occur outside of [[#Rounds]], for example when searching for a key or trying to detect an ambush. A "player character" (PC) rolls one d20 and subtracts the DC to calculate their [[#Success Points (SP)]]. Repeated attempts are usually not allowed.  
2. **Vitality action:** This is just like the above option, but requires the character to spend V (i.e., wear themselves out) for each attempt. Repeated attempts are usually allowed.  
3. **E/V actions:** Usually only relevant during rounds, a character may spend a combination of E and/or V, so long as (a) **at most 1 H is spent** and (b) **E is not larger than H** afterward. After everyone involved declares spent E/V, they simultaneously roll one d20 per spent E/V, keeping the highest value to determine their [[#Success Points (SP)]]. 
### Success Points (SP)
SP determines how well one succeeds. Zero or higher corresponds to success, negative corresponds to failure, with \+10 being "wild success" and \-10 being "abysmal failure". 
### Modifiers
Skills, items, and the situation can modify SP, often specified as a number to add or subtract. All characters have "trait" modifiers (listed above), with "0" corresponding to "an average, untrained adult human". Which modifier(s) apply to a given situation is determined by the narrator.
## Rounds
When timing is important (e.g., combat), play is broken into "rounds", in which characters take turns performing [[#Actions]]. The initial turn order is determined by the situation, or an "initiative" roll (below), at the narrator's discretion. At the start of a character's turn, they regain 2 energy (+2E) and remove any excess so that E is not larger than H afterward.
### Initiative
To establish the turn order, everyone spends E/V to roll with their Initiative (I) trait modifier. Turns are ordered from highest to lowest score. Ties favor those with a higher initiative trait, followed by those having spent more E/V, followed by single-die contested initiative rolls without any E/V cost. Energy spent on initiative does **not refill on the first turn** (it is considered part of the first turn).  
### Actions
During each turn, characters may perform as many actions as they please. All actions expend E/V and nominally involve rolling against a DC to succeed (often DC1, so no roll is really required), with the exception of "delay". The person controlling the character must declare the action and wait a moment before rolling to allow others to contest. 
#### Contest 
After declaration, all actions can be contested by other characters, provided it is possible within the narrative. Characters wishing to contest may declare their intent prior to the roll. All involved characters then secretly choose how much E/V to spend (e.g., by selecting a face of a die and hiding it under their hand). Everyone then reveals their choice and rolls. If the largest contesting score exceeds the original DC, this serves as the new DC for the action.
#### Common Actions
Below are some common actions one might declare during rounds. Each action below requires spending E/V and rolling against a DC. Other actions are possible at the narrator's discretion.
- **Move:** DC1 to move a character's speed value (nominally 10') on normal terrain, and higher DC for difficult terrain. DC1 for running on normal terrain, higher for difficult terrain.
- **Draw / change a weapon / item:** DC1
- **Take cover:** Narrator and situation determine DC, achievable cover, and resulting defensive mods / armor bonuses.
- **Hide:** DC is determined by situation, environment, opposing rolls (see "Contests" below), mods, and the narrator.
- **Lie down / get up:** DC1 under normal circumstances.
- **Anticipate and help:** Characters may allocate E/V to help with a specific action of another character in the future. If the anticipated action happens before your next turn, you may add your roll the allocated E/V (using your own mods) to that of the character performing the anticipated action. The allocated E/V can only be used for the anticipated action, and if you or the other character performs a different action or contest prior to the anticipated action, the allocated E/V is removed (lost). Prior to committing E/V, the narrator must approve and discuss any relevant modifiers.
- **Attack:** Characters may spend E/V to attack another character (all characters may choose to [[#Contest]]). Everyone adds their combat class (CC) to their scores (scoring 0+CC if they do not roll). The successful character (attacker, defender, or helper) inflicts one damage plus bonuses that depend on the involved equipment, skills, and methods, provided they are within range. If multiple people on the same side of the contest succeed, they can choose who inflicts the damage.
- **Delay (0 E/V):** At the start of their turn (after refilling energy), a character may delay their turn until after another character's. This permanently adjusts the turn order. (They do not receive another energy refill on their next turn.)
## Damage
Each damage point removes one health (H), and the amount of energy (E) must also be reduced if needed to ensure it is not larger than the remaining health (see [[#Energy and Vitality]]).
* **Unconscious:** When H reaches zero, the character is unconscious. They fall down and cannot take any actions until H is increased to a positive value.
* **Death rolls:** At the start of the character's turn, they must roll one d20 for each *negative* H against DC10, gaining one H for each success and losing one for each failure. The resulting H cannot exceed 0, i.e., characters remain unconscious once stabilized. Characters are *dead* if H is *below* the negative of its maximum value (nominally below -8).
* **Some sources of damage**  
	* **Combat:** A successful combat contest deals one damage to the losing character plus bonuses. Normally, one computes damage by dividing SP by a "Damage Threshold" (DT) associated with the involved equipment or skills, rounding down. If multiple characters and / or multiple damage sources exist, the successful combatants may choose which one to use.
	* **Falling:** A character falling onto a hard surface can be viewed as the surface "attacking" them with bludgeoning damage, contested by the falling character. Instead of the surface rolling, however, its DC is equal to the height from which the character fell in feet. If the surface "succeeds", it inflicts 1 damage plus a bonus determined by its DT. For this the player's CC can only include armor (no weapons). Suggested DTs for reference:
		* Grass: DT5
		* Wood floor: DT4
		* Hard dirt: DT3
		* Rock: DT2
		* Sharp rocks: DT1
	* **Drowning:** Characters under water contest a rising DC with their Constitution (C) modifier. The water's DC is equal to the time spent under water divided by 10 seconds, rounding down. Unlike other damage, all drowning damage is fully recovered after resurfacing and breathing fresh air.
## Rest
After 1 hour of sleep or 2 hours relaxation, roll one d20 and regain 1V and 1A upon success. DC1 when resting in a comfortable place, and higher for harsher conditions.  
## Proficiency
As you do (or attempt) actions, you get better at those actions. At the narrator's discretion (e.g., after a great success, great failure, completed battle, a week of practice, etc) an experience point (XP) may be awarded to the player. 

XP may be "spent" to increment a trait modifier. For trait modifiers having value 0 or higher, this costs XP equal to the *next incremented value* -- it is harder to improve if you're already good. Incrementing a trait modifier with a negative value costs XP equal to the absolute value of the *starting value* -- it is harder to improve if you're terrible. For example, someone with +1 dexterity must spend 2 XP to increase this value to 2, while someone with -3 wisdom must spend 3 XP to increase this to -2. 

XP may also be spent to gain skills as outlined in the skill trees of the campaign.

At the narrator's discretion, awarded XP may be associated with (and only spent on) specific traits, skills, inherent abilities, items / classes of items that were used to get the XP, or they can just be general purpose for simplicity. 
# House Rules
* **Critical Success:** A 20 shown on a die (natural 20) can
	* add an additional damage point
	* correspond to an automatic wild success
* **Critical Fail:** A 1 shown on a die can correspond to automatic and / or abysmal failure. 
# Equipment
## Carrying Capacity and Penalties
If you're okay with bookkeeping, all items carried have a weight, and characters pay a penalty if they carry more than their carrying capacity. The default capacity is C+P+5, and all actions require one extra E/V for each surpassed multiple of this value. For example, if someone has a capacity of 7 and is carrying weight 15, they must spend 2 extra E/V for each action. 
## Combat Equipment
Combat equipment are specified by these attributes:
1. **Type:** What kind of damage the equipment inflicts with an attack, e.g., impact, pierce, slash, fire, cold, ..  
2. **Combat Class (CC):** Added to an combatant's score. 
3. **Damage Threshold (DT):** How to convert success points into [[#Damage]].
Upon success, characters using multiple pieces of equipment may choose which piece of equipment delivers the damage. At most one piece of equipment may be worn on each arm, leg, chest, and head (6 regions total), and one held in each hand.
## Other Penalties
Equipment can come with other penalties, for example, a full-coverage helmet might reduce senses (S).
## Reference Equipment
These examples can provide a reference point for designing new weapons and armor. It will also provide additional options, e.g., a rifle might also be swung like a staff. The cost is an estimate in a world, assuming 1g corresponds to 1 night room & board, and things aren't mass-produced.

### Active Equipment

| Category      | Cost | Equipment     | Type             | CC             | DT      | Wt  | Notes / Mods                 |
| :------------ | :--- | :------------ | :--------------- | :------------- | :------ | :-- | :--------------------------- |
| **Melee**     | -    | Unarmed       | Impact           | P+D            | 14      | 0   |                              |
|               | 0g   | Rock          | Impact           | P+D            | 10      | 1/2 | 1 hand                       |
|               | 0.2g | Staff         | Impact           | P+D+4          | 12      | 1   | 2 hands                      |
|               | 1g   | Spear         | Pierce<br>Impact | P+D<br>P+D+4   | 7<br>12 | 1   | 2 hands                      |
|               | 2g   | Claw Gauntlet | Slash<br>Impact  | P+D<br>P+D     | 7<br>10 | 1   | arm                          |
|               | 1g   | Dagger        | Pierce<br>Slash  | D+S<br>P+D     | 7<br>9  | 1/2 | 1 hand                       |
|               | 5g   | Foil          | Pierce           | D+S            | 9       | 1/2 | 1 hand                       |
|               | 8g   | Rapier        | Pierce Slash     | D+S<br>D+S+2   | 7 <br>8 | 1   | 1 hand                       |
|               | 8g   | Short Sword   | Slash Pierce     | P+D+2<br>D+S   | 6<br>5  | 1   | 1 hand                       |
|               | 12g  | Broadsword    | Slash Pierce     | P+D+1<br>P+D-1 | 5<br>4  | 2   | 2 hands                      |
|               | 6g   | Mace          | Impact           | 2P-2           | 6       | 2   | 1 hand                       |
|               | 7g   | Warhammer     | Impact           | 2P-4           | 5       | 3   | 1 hand                       |
| **Ranged**    | 8g   | Bow           | Pierce           | D+S-2          | 8       | 1/2 | 2 hand                       |
|               | 12g  | Longbow       | Pierce           | P+S-3          | 7       | 1   | 2 hand                       |
|               | 12g  | Crossbow      | Pierce           | D+S            | 8       | 1   | 2 hand, 1 E/V action to load |
|               | 100g | Handgun       | Pierce           | D+S            | 2       | 1/2 |                              |
| **Defensive** | 3g   | Wooden Shield | Impact           | P+D            | 10      | 2   | 1 hand                       |
|               | 8g   | Iron Shield   | Impact           | 2P-4           | 9       | 4   | 1 hand                       |
|               | 12g  | Steel Shield  | Impact           | 2P-2           | 9       | 3   | 1 hand                       |
| **Armor**     | 10g  | Iron Helm     | Impact           | P+D            | 10      | 2   | head, -1S                    |
|               | 0.2g | Cloth         | Impact           | 0              | 14      | 0   | CC & Wt per region           |
|               | 5g   | Leather       | Impact           | 1              | 14      | 1/2 | CC & Wt per region           |
|               | 8g   | Chainmail     | Impact           | 2              | 13      | 1   | CC & Wt per region           |
|               | 4g   | Wood          | Impact           | 2              | 12      | 1   | CC & Wt per region           |
|               | 15g  | Iron          | Impact           | 3              | 10      | 3   | CC & Wt per region           |
|               | 25g  | Steel         | Impact           | 3              | 10      | 2   | CC & Wt per region           |

# **Character Building**

A character sheet should contain at least:
* The character's name, age, and a few descriptive words  
* Ability modifiers that deviate from their default values  
* Vitality (Health and Ability points)
* Any equipment, clothing, cash, skills, etc.

Below is a list of potential abilities beyond the inherent abilities above. 
1. **Animal kinship:** How well one understands animals and how to interact with them.  
2. **Charisma:** How much one naturally endears themselves to others.  
3. **Performance:** How well one can perform and entertain people.  
4. **Persuasion:** How persuasive one is to people.  
5. **Deception:** How well one can deceive people.  
6. **Intimidation:** How well one can intimidate people.  
7. **Investigation:** How well one can find things, e.g., clues, objects, people, etc.  
8. **Science:** One's scientific knowledge  
9. **History:** One's knowledge of history.  
10. **Medicine:** One's knowledge of medicine.  
11. **Arcana:** One's knowledge of things pertaining to magic.  
12. **Magic sensing:** One's intuition about and ability to feel when magic is present and / or discern magic types.  
13. **Religion:** One's knowledge of religion.  
14. **Nature:** One's knowledge of nature (and ability to survive in it).  
15. **Sleight of hand:** One's ability to perform tricky maneuvers with hands, e.g., pickpocketing, tricks, etc..   
16. **Stealth:** One's ability to hide and move stealthily.  
17. **Distance Vision:** One's ability to see long distances.  
18. **Hearing:** How well one can hear and discern quiet noises.  
19. **Touch:** How well one can discern what they touch and sense vibrations, temperature changes, wind, etc.  
20. **Taste:** How well one can discern different tastes.  
21. **Smell:** How well one can discern different smells.  
22. **Tinkering:** How well one can build and make electrical / mechanical things work. 

One method to generate characters is to repeatedly roll a die to choose which of these to increase and which to reduce (e.g., by a d4). Or you can go through each and roll 2d4, one to increase the value and one to decrease it. You will also want to decide your starting equipment and cash.