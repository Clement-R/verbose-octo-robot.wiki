# Introduction


## Elevator Pitch
*Verbose* (Name TBD) is a 2-D side-scrolling rogue-like action adventure game where you will play as a greedy adventurer in quest for power and loot !

You will explore the insides of the great monsters and the insides of the monsters within. Keep going deeper down the monsters hole and find a way to [TBD]

# Input Layout
[KEYBOARD AND CONTROLLER LAYOUT]

# 3C
The game works in a 2.5D space. Meaning that the game will be rendered fully in 2D and collision calculations will only be made in 2D while we will cheat for depth perception and feedback.

The Y position of the character determines its ordering for the camera (the lower it gets, the more it gets in front).

## Movement
![Verbose Character Movement](images/Move.gif)
Moving the character is fairly traditional, as we should not change how the controller input behaves to fake depth.

Position of the character is always at the bottom of the sprite (shown by the red dot)

When going up slopes,  the system will fake a Y input on the character controller to force going up or down the slop or stairs depending on the wanted angle. This should not be additive to the player's stick input, but serve as a new "zero" horizontal line" for movement.

## Dash
*WIP. This is only a braid dump for now*

You can dash to go faster for a small amount of time and get away from enemies.

During Dash, you cannot receive damage.

After doing a dash, you are immobilized for a tiny moment (you went far quickly, but this should not be overused to speed your way through the level way faster than walking speed.)


## Jump
![Verbose Character Movement](images/Jump.gif)
When jumping, the Y position of the player character should not move (unless the players moves during jump).

When jumping, only the sprite and associated collision triggers and boxes will follow.

When the character falls back down, if it encounters a collision that can be stepped on, it will update it's "Z" position accordingly.

### Fake Height
To fake height, the game will use a fake "Z" variable, and a "height" variable for each actors affected by height.

If the actor Z is higher than another actors Z+Height (and collision is active), that means the the first actor can walk on top of the other.

Z value does not affect Y value or hitboxes. You can be higher up, but if an enemy has a great range, it can still hit you.

# Combat
You fight using a melee weapon throughout the whole experience. But don't get to attached to it, you will be changing it a lot.

[HITBOX SCHEMATIC]

Attacking with the sword is done with the press of a button. Depending on the weapon, the attack will change according to three variables

## Attack Sequence
![Combat](images/Combat.gif)

Attacking in Verbose can be separated in 5 different phases : **Anticipation, Strike, Follow Through, Recovery**

### Anticipation


### Strike

This correspond to the time and force the blade take to hit the target. During this time, the weapon does not inflict damage. This section is made to be quick or, if needed, add anticipation to movement before strike

### Follow Through

This is the time where the weapon inflict damage. As long as the weapon is at this state, it will deal damage.

But during this tim

### Recovery

This is the time the weapon make to return to original position before being able to strike again.

## Attack behavior depending on movement

| (Atk) | -> + (Atk) | (Jump) ... (Atk) |
| :---: | :--------: | :---: |
| ![](images/Static.gif) | ![](images/Movement.gif) | ![](images/JumpAtk.gif) |
| | During the Strike phase, the character will dash in the movement direction | During the Strike phase while in the air, the player floats in place before falling down again|

# Weapons
In Verbose, weapons are randomized and stats are defined by weapon parts and statistics scaling by level.

[SWORD SCHEMATIC]

All *"swords"* are composed of 3 parts **Handle**, **Guard** and **Blade**

## The Handle
A light handle allows quick handling
(Strike  -- / Anticipation --)

## The Guard
Give ... but may also give special effects

## The Blade
Defines Strengh and weight of the weapon
(Attack ++ / Anticipation ++ / Recovery +)


# Level Design


# Monsters


# Boss