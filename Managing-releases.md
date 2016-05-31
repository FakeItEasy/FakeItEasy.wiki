Traditionally we've tried to maintain a frequent stream of small releases with FakeItEasy, at times getting one out every 3–4 weeks or so, but there's been no strict schedule.
Generally we release a new version when the mood strikes us. Maybe when a significant issue has been fixed, or several smaller ones.

Each production-ready release (basically not a beta) has associated with it a [GitHub Release][releases], 
a [Milestone][milestones], and a "Release Issue" that serves as a checklist for the release procedure. Generally the GitHub Release, Milestone, and Relase Issue for the next release are all created by build targets while releasing the
current version of FakeItEasy.

### Release Notes
We maintain release notes as the text of the GitHub Release, which is kept in "Draft" mode until the new package is released. The text will be a list of fixed issues (for both the main package as well as the Analyzer) as well as thanks to any community members who've contributed (code, documentation, issues, significant discussion, whatever) to the release.

Try to update the description of the Release as soon as public-facing issues (e.g. bug fixes, features, or changes, but not refactoring or build improvements) are fixed and ready to be released in the next package. The GitHub release notes will be visible to the public once the package is released and will be referenced by the NuGet package's release notes.

### Pre-production (beta) releases

We infrequently issue pre-production releases. Notable exceptions are when a particularly hard to reproduce bug has
been reported and we want to distribute a fix for user testing, or in preparation for a long-running major release,
e.g. the [2.0.0 release](https://github.com/FakeItEasy/FakeItEasy/issues/336).

The release process for the pre-production versions is similar to that for releasing a production version, except
that pre-production releases have their own GitHub Release and Release Issue, but they participate in the planned
production release's milestone.

When we decide to issue a pre-production release:

- Create the GitHub Release and Release Issue via a build target:
  ```
  build.cmd pre_release[beta001]
  ```

  The release suffix (`beta001` above) is required.
- Change `VERSION_SUFFIX` on the [CI Server][ci_server] to the matching version suffix
- Develop as normal, using the production release's milestone, and when the pre-production release is ready to go public,
  follow the checklist in its Release Issue.

[releases]: https://github.com/FakeItEasy/FakeItEasy/releases
[milestones]: https://github.com/FakeItEasy/FakeItEasy/milestones
[ci_server]: http://teamcity.codebetter.com/admin/editBuildParams.html?id=buildType:bt929