# Definitions
## Field Relative Directions
- 'AMP-side' and 'SOURCE-side' refer to the side of the field where both the AMPs / SOURCEs are located respectively.
- 'CENTERLINE' refers to the white line that splits the field down the center into RED and BLUE sides respectively.

## Start Position Labeling
There should be only 4 starting positions for the robot. These starting positions should be labeled alphabetically starting at 'A' and ending at 'C' (except for the position in front of the speaker, which should be labeled with 'S'). 

The labels should increase from AMP-side (Position 'A') to SOURCE-side (Position 'C'), as well as the position in front of the SPEAKER (Position 'S').

*Start Positions Label Map (Excluding Position 'S')* <br>
![Start Position Label Map](https://i.postimg.cc/76yfZxLX/start-labels-field-2024.png)

## Action Shorthands
- Scoring Actions
  - Speaker - 'S'
  - Amp - 'A'
  - Trap - 'T'
- Intake Actions
  - Preload - 'P'
  - Wing - 'W'
  - Centerline - 'C'


# Naming Scheme
*ALL* autos should be labeled with the [Starting Position](#start-position-labeling), followed by an identifiable and concise name, followed by a list of actions using the [Action Shorthands](#action-shorthands) (individual shorthand should be separated by dashes). <br>
*If the name specifies 'note' it should mean speaker by default. Anything otherwise should be specified differently, such as just 'amp'*

Ex: <br>
`PosA 2note p-s-w-s` start at position 'A', preload, score at speaker, intake at wing, score at speaker.