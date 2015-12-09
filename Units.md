## Creating a unit
- A unit is an entity in the dungeon, whether it's a NPC or player
- Minimum required fields [read more](https://github.com/butterscotchstallion/SpiffyRPG/wiki/Database-Schema#spiffyrpg_units)
  - name
  - description
  - experience 

## NPC vs PC
- The determining factor in most places is the value of `limnoria_user_id` which is 0 for NPCs

## Unit dialogue
- Any unit can have dialogue. Refer to the [spiffyrpg_unit_dialogue table](https://github.com/butterscotchstallion/SpiffyRPG/wiki/Database-Schema#spiffyrpg_unit_dialogue) for specific properties
  - `context` can be "win" or "intro" (so far) which determines when these dialogue lines are chosen

## Unit Effects
- Units can have effects which influence their stats or behavior
- You can see the description of any effect using the `effect` command

## Script to generate unit SQL
- Should generate insert statement for `spiffyrpg_units`
- Uses the resulting primary key to add unit to `spiffyrpg_dungeon_units`
- Adds any effects to `spiffyrpg_unit_effects`
