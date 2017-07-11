Traditionally we've tried to maintain a frequent stream of small releases with FakeItEasy, at times getting one out every 3–4 weeks or so, but there's been no strict schedule.
Generally we release a new version when the mood strikes us. Maybe when a significant issue has been fixed, or several smaller ones.

Each production-ready release has associated with it a [GitHub Release][releases], 
a [Milestone][milestones], and a "Release Checklist Issue" that documents the release procedure. Generally the GitHub Release, Milestone, and Release Checklist Issue for the next release are all while releasing the
previous version of FakeItEasy.

### Release Notes
We maintain release notes as the text of the GitHub Release, which is kept in "Draft" mode until the new package is released. The text will be a list of fixed issues (for both the main package as well as the Analyzer) as well as thanks to any community members who've contributed (code, documentation, issues, significant discussion, whatever) to the release.

Try to update the description of the Release as soon as any issues (e.g. bug fixes, features, changes, refactoring, or build improvements) are fixed and ready to be released in the next package. The GitHub release notes will be visible to the public once the package is released and will be referenced by the NuGet package's release notes.

### Pre-production (beta) releases

We infrequently issue pre-production releases. Notable exceptions are when a particularly hard to reproduce bug has
been reported and we want to distribute a fix for user testing, or in preparation for a long-running major release,
e.g. the [2.0.0 release](https://github.com/FakeItEasy/FakeItEasy/issues/336).

The release process for the pre-production versions is similar to that for releasing a production version, except
that pre-production releases have their own GitHub Release and Release Issue, but they participate in the planned
production release's milestone.

When we decide to issue a pre-production release:

- Create the GitHub Release and Release Issue. Currently we have no helper tasks for this, and it must be done manually. 
  Here's a template for the release checklist issue:

  ```
    Can be labelled **ready** when all other issues destined for this release are done.
    
    - [ ] ~~run code analysis in VS in *Release* mode and address all coding and style violations (send a regular PR which must be merged before continuing)~~
    - [ ] ensure completeness of draft [release notes](https://github.com/FakeItEasy/FakeItEasy/releases), including non-owner contributors, if any
    - [ ] rename the draft `vNext` release to x.y.z-beta001 (or whatever)
    - [ ] create a new draft `vNext` release to replace the old one
    - [ ] tag develop with x.y.z-beta001 and push to upstream. This will push the nupkgs to [nuget.org](https://www.nuget.org/profiles/FakeItEasy)
    - [ ] de-list pre-release or superseded buggy NuGet packages if present
    - [ ] attach all nupkgs from the [tagged build](https://ci.appveyor.com/project/FakeItEasy/fakeiteasy/history) to the GitHub Release
    - [ ] publish the GitHub release
    - [ ] tweet, mentioning contributors, and post link as comment here for easy retweeting ;-)
    - [ ] post tweet in [Gitter](https://gitter.im/FakeItEasy/FakeItEasy)
    - [ ] close this issue
  ```
- Label the release checklist issue with **build** and **documentation**.
- Attach the release checklist issue to the (production) milestone.

[releases]: https://github.com/FakeItEasy/FakeItEasy/releases
[milestones]: https://github.com/FakeItEasy/FakeItEasy/milestones
[ci_server]: https://ci.appveyor.com/project/FakeItEasy/fakeiteasy/settings