# Functional Designs

* [Enemy AI Pathfinding Functional Design](https://github.com/Mitchel2004/ProefProeve/wiki/Functional-Designs#enemy-ai-pathfinding-functional-design)
* [Interaction System Functional Design](https://github.com/Mitchel2004/ProefProeve/wiki/Functional-Designs#interaction-system-functional-design)
* [Health System Functional Design](https://github.com/Mitchel2004/ProefProeve/wiki/Functional-Designs#health-system-functional-design)
* [Stamina System Functional Design](https://github.com/Mitchel2004/ProefProeve/wiki/Functional-Designs#stamina-system-functional-design)
* [Spawn System Functional Design](https://github.com/Mitchel2004/ProefProeve/wiki/Functional-Designs#spawn-system-functional-design)

---

## Enemy AI Pathfinding Functional Design

### Behavior

We want the Enemy to have 3 different states:

#### Roaming

The enemy will start by roaming. It will choose random positions in the level to move to until it sees the player.

#### Chasing 

When the enemy sees the player within its sight range (5m) it will switch states to chase the player until the player is out of range. After which it will forget the player after \~15 seconds. 

#### Attacking

If the enemy is close enough (50cm radius) to the player it will attack and deal damage. After attacking the enemy will be in cooldown for 2\~3 seconds to give the player time to flee.

---

## Interaction System Functional Design

### Concept

With an interaction system we want to be able to collect items by pressing a key (presumably `E` or `F`) or colliding with them. The system should be scalable so we can reuse it for different objects.

### Input System

The interaction system also requires an input system, which will handle the key presses on interactable objects. For this project, only keyboard keys need to be handled.

---

## Health System Functional Design

The health system should keep track of the players ~3 lives and handle being damaged by decrementing the amount of lives.

---

## Stamina System Functional Design

The stamina system will work together with the interaction system. The player will collect apples to gain stamina points, which will be displayed with a stamina bar.

When the player sprints by pressing the `Shift` key, the stamina bar will go down. When the player runs out of stamina, the player can no longer sprint.

Each apple gives the player ~12.5% stamina.
<br/>
Sprinting increases the player's speed by 

---

## Spawn System Functional Design

The Spawn system will make sure the key can start at an undefined amount of spawn points to add replayability.