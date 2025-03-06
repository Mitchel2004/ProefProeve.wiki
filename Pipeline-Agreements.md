# Pipeline Agreements

## General Pipeline

### Engine

We will use **Unreal Engine 5.5.3** with Blueprints.

### Revision Control

We will use GitHub for Revision Control and documentation.
<br/>
Documentation will first be written in Google Docs, which can then be converted to Markdown (.md) to be posted on the Wiki.

All writing will be done in **English**.

#### Git

We will use Git for Version Control.
<br/>
For Git, we use [GitHub Desktop](https://github.com/Mitchel2004/ProefProeve/wiki/Github-desktop) and/or [Sourcetree](https://github.com/Mitchel2004/ProefProeve/wiki/Sourcetree).

### Scrum

We will use Trello for scrum planning.

Stand-ups are documented in a text file (Microsoft Word) and is posted in our Microsoft Teams channel every week.

---

## Development Pipeline

First we make a functional design of a feature, so we know what we want to make.
<br/>
After that, a technical design is made. That helps with understanding how we are going to implement the feature and possible optimizations.

Because we are only 2 developers, we will review each other's pull requests based on the [Pull Request Conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#pull-requests).

---

## Art Pipeline

### Material instances

For every material we need we use a material instance based on `M_Materials` this makes it easier to add the BaseColor, Normal, ORM textures to a material. It also makes it easier for unreal enginge to load materials.