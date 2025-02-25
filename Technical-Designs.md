# Technical Designs

* [Enemy AI Pathfinding Technical Design](https://github.com/Mitchel2004/ProefProeve/wiki/Technical-Designs#enemy-ai-pathfinding-technical-design)
* [Interaction System Technical Design](https://github.com/Mitchel2004/ProefProeve/wiki/Technical-Designs#interaction-system-technical-design)

---

## Enemy AI Pathfinding Technical Design

### Concept

For this pathfinding system, I want to utilize Unreal Engine’s AI system. To make an Enemy’s pathfinding that can:

- Follow the player
- Attack/Jumpscare the player

The enemy should also be able to have the correct animations and play different sounds like walking, attacking and maybe an ambient sound.

### Research

#### Unreal’s AI system

Sources:   
* [Unreal Engine AI with Behavior Trees | Unreal Engine](https://www.youtube.com/watch?v=iY1jnFvHgbE)  
* [How to Make a Simple Behavior Tree in Unreal Engine 5 - Advanced AI](https://www.youtube.com/watch?v=QJuaB2V79mU&t=613s)  
* [Artificial Intelligence in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/artificial-intelligence-in-unreal-engine) 

There are different assets that can be used to create reactive AI in Unreal Engine.

##### Behaviour Tree

Is a tree of tasks that the AI pawn can do. There are different types of nodes that can be used in a behavior tree. Nodes in a branch are executed from left to right.

###### Composites

Defines the root of a branch and the order of how the branch is executed.  
There are two types:

- Sequence executes every child node in order until one fails.  
- Selector finds the first child node that doesn’t fail.

###### Decorators

Also known as conditionals in other Behaviour Tree systems. They define whether or not a branch in the tree or one node can be executed.

###### Services

Execute at a defined frequency if their branch is executed.

###### Tasks

Nodes that do things like moving or changing blackboard values.  
They can have Decorators and Services attached to them. Custom tasks are made with blueprints.

##### Blackboard

A place where data is stored for decision making. It is mostly used with Behaviour Trees but it can also work without.

##### Environment Query

Allows the AI to get data about the environment. You can use different tests to produce the data that you need from the environment.

### Design

I want the enemy to have different states.

- Roaming
- Chasing
- Attacking

I want the states to be handled by a Behaviour Tree. All the data should be handled from the Blackboard. And I want it to use Environment Queries for a more realistic calculation.

```mermaid
---
title: Behavior Tree Design
---
flowchart TB
    root[Root]-->selector1((Selector))
    selector1-->roam[Roam]
    selector1-->sight{Player in sight?}
    sight-- True -->selector2((Selector))
    sight-- False -->root
    selector2-->chase[Chase player]
    selector2-->range{Player in attack range?}
    range-- True -->attack[Attack]
    range-- False -->root
```

The animation can be handled via an Animation Blend Space, an asset where you can set 2 different animations and blend between them with a value. The sound can be randomly played via the AI controller and ambience can be played on start and loop.

---

## Interaction System Technical Design

### Concept

With an interaction system we want to be able to collect items by pressing a key or colliding with them. The system should be scalable so we can reuse it for different objects. 

### Design

A blueprint interface can be used to give interaction functionality between the player and objects. A raycast/collider would detect objects and check if they implement the interaction interface. If they do, the interface functions get called on the object.

A raycast would be used to manually interact with objects, by pressing a key for example. An indicator on the player's screen could make it clear to the player that something is interactable.

A collider would be used to “automatically” interact with objects. This is useful if, for example, a collection system is needed.

```mermaid
---
title: Interaction System
---
flowchart TB

subgraph Collider
direction TB
    collide[Object collides with player]-->implementColl{Does object 
    implement interface?}
    implementColl-- True --->executeColl[Execute interface function]
    implementColl-- False -->collide
end

subgraph Raycast
direction TB
    detect[Raycast detects object]-->implementRay{Does object 
    implement interface?}
    implementRay-- True -->display[Display indicator]
    display-->executeRay[Execute interface function]
    implementRay-- False -->detect
end
```