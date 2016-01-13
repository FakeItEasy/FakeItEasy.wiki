We use [Waffle](https://waffle.io/FakeItEasy/FakeItEasy) for a Kanban style view of the issues and their progress. The FakeItEasy owners will move the issues across the board as they progress, which also updates the [[workflow labels|Issue-labels#workflow]] accordingly).

### Columns

* **Backlog** - the default placement of all new issues. Issues in the backlog are yet to be understood or require analysis and/or discussion with regard to functionality, implementation, etc.
* **Ready** - the issue is understood, labelled correctly and work can commence immediately.
* **In Progress** - the issue is currently being worked on.
* **Done** - work has finished on the issue and it can be closed. In the case of a code change, this means the work has been merged to master and the functionality is complete. In the case of a question, the question has been answered and the user asking the question has acknowledged it. Other issues types as appropriate.

The columns **Ready** and **In Progress** correspond to the labels of the same names. The communication between GitHub and Waffle is two-way.

In GitHub, if you assign one of these labels to an issue, the issue will move to the appropriate column in Waffle. If you remove one these labels from an open issue, the issue will be moved to the "Backlog" column. If you close an issue, the issue will move to the "Done" column. If you reopen an issue, it will move to the "Backlog" column.

If you move an issue to either of the **Ready** or **In Progress** columns in Waffle then the appropriate label will be added to the issue in GitHub (and the label for the previous column will be removed). If you move an issue to the "Backlog" column it will be reopened if closed and either of these labels will be removed. If you move an issue to the "Done" column in Waffle it will be closed and either of these two labels will be removed.