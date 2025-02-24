# Technical Designs

* [Enemy AI Pathfinding Technical Design](https://github.com/Mitchel2004/ProefProeve/wiki/Technical-Designs#enemy-ai-pathfinding-technical-design)
* [Interaction System Technical Design](https://github.com/Mitchel2004/ProefProeve/wiki/Technical-Designs#interaction-system-technical-design)

---

## Enemy AI Pathfinding Technical Design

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