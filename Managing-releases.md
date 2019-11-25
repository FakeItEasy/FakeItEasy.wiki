Traditionally we've tried to maintain a frequent stream of small releases with FakeItEasy, at times getting one out every 3–4 weeks or so, but there's been no strict schedule.
Generally we release a new version when the mood strikes us. Maybe when community member makes a contribution (as this will provide goodwill, get the contribution in their hands sooner, and allow us to thank one contributor at a time), a significant issue has been fixed, or several smaller ones. 

Each production-ready release has associated with it a [GitHub Release][releases], 
a [Milestone][milestones], and a "Release Checklist Issue" that documents the release procedure. The GitHub Release, Milestone, and Release Checklist Issue for the next release all exist during development of a release (with the special version tag "vNext" used in titles in place of an actual version). As part of the release procedure (defined by the Release Checklist Issue) `tools\prepare_release.cmd` is invoked to update the titles of these items, as well as to create new items for the next release.

#### Support branches

In general, our goal is to maintain a single active branch, with features and bug fixes being added to the "minor release train". However, when we're in the middle of a major release, we may want to issue hot fixes or even minor releases in the "old" branch. In that case, we would create a branch named by the old major version plus the word "support, e.g. "support/5.x". In this situation we need a new set of release artifacts (release, milestone, checklist issue), which can be created by invoking prepare_release, telling it to fork a new set of artifacts from the existing ones. Like

```
tools\prepare_release fork 5.vNext vNext
```

And subsequent releases on the support branch would be made via the command `tools\prepare_release next 5.7.2 5.vNext`.
Once a support branch is obsolete, close and/or delete the final unused milestone, release, and checklist issue.

#### Merging support releases into master

After releasing a support version (essentially anything off a support/xxx branch), it should be merged into master using the following script:

```powershell
# Get the latest master and tags from upstream
❯ git fetch --tags upstream master

# Create a branch in which to perform the merge:
❯ git checkout -b merge-5.7.2 upstream/master

# Merge the tag
❯ git merge 5.7.2

# Push and create a pull request…
```

### Release Notes
We maintain release notes as the text of the GitHub Release, which is kept in "Draft" mode until the new package is released. The text will be a list of fixed issues (for both the main package as well as the Analyzer) as well as thanks to any community members who've contributed (code, documentation, issues, significant discussion, whatever) to the release.

Try to update the description of the Release as soon as any issues (e.g. bug fixes, features, changes, refactoring, or build improvements) are fixed and ready to be released in the next package. The GitHub release notes will be visible to the public once the package is released and will be referenced by the NuGet package's release notes.

### Pre-production (beta) releases

We infrequently issue pre-production releases. Notable exceptions are when a particularly hard to reproduce bug has
been reported and we want to distribute a fix for user testing, or in preparation for a long-running major release,
e.g. the [2.0.0 release](https://github.com/FakeItEasy/FakeItEasy/issues/336).

The release process for the pre-production versions is similar to that for releasing a production version, except
that pre-production releases have their own GitHub Release and Release Issue, but they participate in the planned
production release's milestone. The `prepare_release.cmd` script knows about this workflow and will _not_ create a new milestone when it is asked to prepare a release whose version number includes a pre-release suffix.

[releases]: https://github.com/FakeItEasy/FakeItEasy/releases
[milestones]: https://github.com/FakeItEasy/FakeItEasy/milestones