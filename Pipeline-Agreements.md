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

We will use Git for file management.
<br/>
For Git, we use GitHub Desktop and/or Sourcetree. Please refer to the [Version Control Conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions) for information on how to use Git in those programs.

### Scrum

We will use Trello for scrum planning.

Userstories start with the format `#001 | `, where the number is one higher than the previously added userstory. Userstories should always be created in the Product Backlog. This ensures they automatically get an "Art-Tasks" and "Dev-Tasks" checklist.
<br/>
Also add the appropriate MoSCoW label and "Art" and/or "Dev" label, depending on what checklists are used.

In those checklists you add the specific tasks that need to be done for that userstory. The tasks should start with `1 - `, where the number is the next task. When you start working on a userstory, you drag them to the current Sprint Backlog and copy the tasks to turn them into cards. The cards are prefixed with the userstory number, followed by the task number: `#001-1 | `. These cards are dragged into To Do, Doing, On Review and Done as you work on them.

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