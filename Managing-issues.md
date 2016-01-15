### Issue labels

As soon as possible after an issue is created, it should be assigned a proper priority (see Priorities below), as well as appropriate [[general labels|Issue labels#general]]. As the issue progresses, the labels should be kept up to date to reflect any insights gained. An issue must have appropriate labels assigned before it can be moved into the **in-progress** state.

Although GitHub provides a history of label changes, the reasons it can't say _why_ a label changed. When it's not obvious from preceding discussion or standard workflows, do add a comment to the issue recording why a label is changed.

### Priorities

Issues should default to priority level 2 (label **P2**). If an issue is judged to be important, e.g. a major bug, a new feature with great value, etc. then it should be promoted to **P1**. An issue which is a nice to have but less important than others should be demoted to **P3**. If there are very few **P2** issues open then issues may be selectively promoted from **P3** to **P2**.

Generally, higher priority issues should be addressed before lower priority issues.

### Assignment

If an owner decides to work on an issue then they can assign themselves to it. This should usually be done in conjunction with moving the issue from **ready** to **in-progress**.

If a contributor has volunteered to take on an issue and you feel it is suitable for them, add the **taken** label to the issue and add a comment to the issue indicating who it has been taken by. Move the issue from **ready** to **in-progress**. Generally we should be generous in assigning issues to contributors. More complex issues should have a design discussed and agreed up front. Changes to the public API should also have the agreement of at least two owners.

If a contributor has been assigned an issue and becomes unresponsive then the **taken** label should be removed and the issue should be moved back into **ready**. A comment should be added indicating the issue is no longer taken.

### Milestones

A milestone relates directly to a release. As soon as an issue is moved into **in-progress** it should be added to the next milestone in the assumption that it will form part of that release. Note that this should only be done for issues which will form part of the release notes for that milestone. Issues which are of internal concern only, e.g. refactoring, build improvements, documentation (outside of code), etc. do not form part of the release notes for a package and therefore do not form part of a milestone.

### Completing issues
Once an issue has been closed as completed (often by a pull request), thank any contributors. If the issue would result in publicly-visible changes to the package, indicate that contributors will be mentioned in the release note for the next release. Then [[update the draft release notes|Managing-releases#release-notes]].