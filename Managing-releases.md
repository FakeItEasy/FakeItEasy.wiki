Traditionally we've tried to maintain a frequent stream of small releases with FakeItEasy, at times getting one out every 3–4 weeks or so, but there's been no strict schedule.
Generally we release a new version when the mood strikes us. Maybe when a significant issue has been fixed, or several smaller ones.

Each production-ready release (basically not a beta) has associated with it a [GitHub Release](https://github.com/FakeItEasy/FakeItEasy/releases), a [Milestone](https://github.com/FakeItEasy/FakeItEasy/milestones), and a "Release Issue" which serves as a checklist for the release procedure. The GitHub Release, Milestone, and Issue for the next release are all created by targets in the `rakefile.rb` while releasing the current version of FakeItEasy.

### Release Notes
We maintain release notes as the text of the GitHub Release, which is kept in "Draft" mode until the new package is released. The text will be a list of fixed issues (for both the main package as well as the Analyzer) as well as thanks to any community members who've contributed (code, documentation, issues, significant discussion, whatever) to the release.

Try to update the description of the Release as soon as public-facing issues (e.g. bug fixes, features, or changes, but not refactoring or build improvements) are fixed and ready to be released in the next package. The GitHub release notes will be visible to the public once the package is released and will be referenced by the NuGet package's release notes.

### Pre-production (beta) releases

We infrequently issue pre-production releases. Notable exceptions are when a particularly hard to reproduce bug has been reported and we want to distribute a fix for user testing, or in preparation for a long-running major release, e.g. the [2.0.0 release](https://github.com/FakeItEasy/FakeItEasy/issues/336).

The release process for the pre-production versions is a much lighter version of the procedure for releasing a production version:

- run code analysis in VS in *Release* mode and address violations (send a regular PR which must be merged before continuing)
- check draft production release in [GitHub UI](https://github.com/FakeItEasy/FakeItEasy/releases). Update the release notes with recent changes, separating by pre-production version.
    - consolidate the notes, removing mention of the pre-production versions, when releasing the production version
- if necessary, change `VERSION_SUFFIX` on [CI Server](http://teamcity.codebetter.com/admin/editBuildParams.html?id=buildType:bt929)
      to appropriate "-beta123" or similar and initiate a build
- check build
- push updated NuGet packages — the main FakeItEasy package, the Analyzer, or both, depending on which have meaningful changes
- copy release notes from GitHub release to the release notes for the NuGet package(s) (since we don't create a GitHub release for each pre-production build, the GitHub release notes won't be available to the public)
- de-list superseded NuGet packages if present
- tweet, mentioning contributors
- post tweet in JabbR ([fakeiteasy][1] and [general-chat][2]) and Gitter ([FakeItEasy/FakeItEasy][3])
- tag the build. Production releases don't need this step because GitHub takes care of it. For this, just add the tag in your local clone and push to GitHub (perhaps the only time we _push_ a change upstream).

[1]: https://jabbr.net/#/rooms/fakeiteasy
[2]: https://jabbr.net/#/rooms/general-chat
[3]: https://gitter.im/FakeItEasy/FakeItEasy