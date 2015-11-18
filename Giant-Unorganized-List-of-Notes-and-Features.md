SpiffyRPG
=================================
A gluten-free IRC RPG. The theme is internet, technology, and IRC. Choose your character name and class, then battle others to gain experience and items. Your character becomes more powerful as your level increases, and grants access to the most powerful items.

Below is currently the living documentation for the game. Nothing is set and stone and everything is subject to change at this point since it's currently in development. Feel free to add your ideas :)

There is a separate section at the bottom for technical/development details that might not be interested to everyone

# Note: currently in alpha development - documentation may be more up to date than the version of the game deployed on the bot.

Getting started (not currently working)
=================================
- Make sure you are registered and identified with NickServ
- Register yourself with the bot: /msg SpiffyRPG register
!sjoin YourCharacterName Cat (where Cat is your Character Class - more on that below)

# Character Classes and Stat
=================================
- Each class has different strengths and weaknesses that affect HP, battle effects, and which items can be used. In addition, each class has specific effects that may help or hinder them in battle.

## IRC Troll
- 3 STR
- 8 PER
- 9 END
- 9 CHA
- 9 INT
- 3 AGI
- 5 LUC

Weapons
Merriam-Webster Dictionary
Hate

## Internet Tough Guy
- 10 STR
- 5 PER
- 9 END
- 3 CHA
- 1 INT
- 8 AGI
- 2 LUC

Weapons
Sharp edge of a Mtn. Dew can
Brass Knuckles
Switchblade comb / mall ninja stuff ;)

## Attention Whore
- 3 STR
- 5 PER
- 4 END
- 10 CHA
- 6 INT
- 3 AGI
- 4 LUC

## Bot
TBD

## Health Points
Your total health points is determined by this formula. Your HP can also be augmented by items and effects.

`player_level * (STRENGTH + ENDURANCE)`

## Battles
- `!battle [irc nick]` starts a battle and the battle continues until one of the players is dead. You are dead when your HP reaches zero
- Once a player is killed in battle, they remain dead until they battle again, at which point they are resurrected
- When a player is ressurrected, the bot will announce it
Resurrection Sickness will debuff players that have recently fallen in battle

- If no nick is specified, you will battle any registered and living player
You can battle the bot, and the bot will gain experience and items like a player
- Mirror match: the bot will match the level of whomever is attacking it
- Characters with high a LUCK attribute have an increased chance to benefit from events which result in their opponent's item being stolen
- If their opponent does not have any items the attacker can use, they will receive a random useless item that may debuff them
- Battles should be recorded so that they can be replayed

# Streaks
- Consecutive wins or losses can cause different effects
- 3 consecutive wins causes Hot Streak (Rank 1) and Battle Fatigue (Rank 1)

# List of current effects
- `Hot Streak` (Rank 1)` - +5% chance to deal a Critical Strike
- `Battle Fatigue (Rank 1)` - +5% chance to miss
- `Gushing Wound  (Rank 1)` - target suffers 1% of their current HP during each turn

# Class Effects
- Each class has specific effects that are applied in every battle

## IRC Troll
- `SOCKS Proxy (Rank 1)` - Reduces opponent's chance to hit by 5%

## Internet Tough Guy
- `Edginess (Rank 1)` - +5% chance to slice your opponent, causing a Gushing Wound

## Attention Whore
- `Dramatic Entrance (Rank 1)` - +10% chance to distract your opponent, reducing their chance to hit by 5%

# Level Effects
- Your level can also determine whether certain effects are applied.

## Levels 1-5
- Players 1-5 gain effect `Beginner's Luck` which increases chance to hit by 10%

# Effects
- Effects can be beneficial or harmful
- Effect ranks scale based on player level
- Items can cause effects which affect the players and atmosphere
- These effects can include increased experience
- Events can also cause effects: e.g. increased experienced gained from battles on weekends

# Attacks
- Your attack type is determined by your class, level, and whether you have items available. By default all classes will perform melee attacks when there are no items available

## Chance to hit
- Base chance to hit is `80% + AGILITY`
- Effects can augment this value

# Critical Strikes
- There is a 5% chance to deal a `Critical Strike`, which doubles the total amount of damage dealt. This value can be augmented by effects.

# Damage Type
- This feature is intended to introduce an element of skill by allowing you to choose to attack players/classes that are vulnerable to the damage type your character deals. For example, Frost damage would be effective against a water type Pokemon (placeholder example: please replace)
- Damage type is determined by attack type and the item equipped
- If you do not equip a specific item, one will be equipped at random

# Items
- Items can be obtained when defeating a player with a fatal blow, random time-based events, or trading with other players
- Classes can only equip items appropriate for their class, superfluous items may be traded with others

# Equipping Items
- `!inventory` will show the contents of your inventory
- `!equip` Verbatim Item Name will work
- `!equip` will equip any item that is similar to what you attempt to use as a convenience feature. For example: if you had an item called "Frozen Hot Pocket" you can equip it like so: !equip fro (assuming there is only one match)
- If there are multiple matches for that search all matches will be shown in response
- If you do not equip a specific item, your items will be used at random during each battle
- If you have any, you can PM the bot to equip a specific item prior to a battle in order to enhance your ability to face your foe(s)
- The items you have equipped, if any, determine your attack type

# Development Notes
- This project will use Semantic Versioning (http://semver.org/)
- Battles and attacks are stored so that they can be replayed later!

## When a battle starts:
- A list of the current effects is stored and updated as the battle progresses. Attacks can cause effects as well
- A list of the current events is stored

## SQL table notes

spiffyrpg_battles
- id INT PRIMARY KEY
- attacker_player_id INT
- target_player_id INT
- battle_effects_id INT FK
- battle_events_id INT FK
- battled_at TIMESTAMP

spiffyrpg_attacks
- id INT PRIMARY KEY
- battle_id INT FK
- attacker_player_id INT FK
- target_player_id INT FK
- damage_type_id INT FK
- is_critical_strike INT DEFAULT 0
- is_killing_blow INT DEFAULT 0
- attacked_at TIMESTAMP

spiffyrpg_effects
- id INT PRIMARY KEY
- name TEXT
- description TEXT
- affects_min_level INT
- affects_max_level INT
- rank INT DEFAULT 1

Battle effects may or may not affect a player

spiffyrpg_battle_effects
- id INT PRIMARY KEY
- battle_id INT FK
- effect_id INT FK
- created_at TIMESTAMP
- target_player_id INT DEFAULT 0
