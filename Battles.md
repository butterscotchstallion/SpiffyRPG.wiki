# Overview
- Battles can be initiated by a number of ways
- Battles continue until all party members' HP reaches zero

## Player HP
- Player HP is calculated like so: `hp = 20 * player_level`

## Attacks
- There is a base '5%' chance for your attacks to miss
- There is a base '5%' chance for your attacks to critically strike, dealing twice the amount of damage

## Attack Damage
- Attack damage is calculated like so: `damage = 1d5 * player_level`

## Experience Gain
- Winning a battle earns you `100 / target_player_level`
- Losing a battle earns you `5 * attacker