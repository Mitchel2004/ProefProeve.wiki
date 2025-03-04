# Functional Designs

* [Enemy AI Pathfinding Functional Design](https://github.com/Mitchel2004/ProefProeve/wiki/Functional-Designs#enemy-ai-pathfinding-functional-design)
* [Interaction System Functional Design](https://github.com/Mitchel2004/ProefProeve/wiki/Functional-Designs#interaction-system-functional-design)
* [Stamina System Functional Design]()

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

## Stamina System Functional Design

