# Scrum Conventions

* [Trello Conventions](https://github.com/Mitchel2004/ProefProeve/wiki/Scrum-Conventions#trello-conventions)

---

## Trello Conventions

### Lists
We use trello list in two ways:
* Backlogs for user stories.
* To Do, Doing, On Review and Done lists for task cards.

### Backlogs
We have two types of backlogs the product backlog and the sprint backlog. All user stories are created in the product backlog and moved to the sprint backlog of the correct sprint. Each sprint a new sprint backlog list is created and the old one will be moved to the end of the trello board with all **Completed** user stories. If a user story is not completed it is moved to the new sprint backlog.

### User Stories
Userstories start with the format `#001 | `, where the number is one higher than the previously added userstory. Userstories should always be created in the Product Backlog. This ensures they automatically get an `Art-Tasks` and `Dev-Tasks` checklist.
Also add the appropriate `MoSCoW` label and `Art` and/or `Dev` label, depending on what checklists are used.

In those checklists you add the specific tasks that need to be done for that userstory. The tasks should start with `1 - `, where the number is the next task. When you start working on a userstory, you drag them to the current Sprint Backlog and copy the tasks to turn them into task cards. 

### Task lists

#### To Do
All Task Cards are first placed in this list.

#### Doing
When someone starts working on the task it is moved to this list.

#### On Review
When the task is done and a [pull request](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#pull-requests) has been made it is moved to this list.

#### Done
When the [pull request](https://github.com/Mitchel2004/ProefProeve/wiki/Version-Control-Conventions#pull-requests) has been merged it is moved to this list.

### Task Cards
When a user story is moved to the sprint backlog, task cards are made from the checklists int the user story. The cards are prefixed with the userstory number, followed by the task number: `#001-1 | `. These cards are dragged into To Do, Doing, On Review and Done as you work on them. At the end of the sprint all cards in the [done checklist](https://github.com/Mitchel2004/ProefProeve/wiki/Scrum-Conventions#done) will be labelled with a sprint label to show in wich sprint the task was completed.



