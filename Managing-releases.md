Traditionally we've tried to maintain a frequent stream of small releases with FakeItEasy, at times getting one out every 3–4 weeks or so, but there's been no strict schedule.
Generally we release a new version when the mood strikes us. Maybe when a significant issue has been fixed, or several smaller ones.

Each production-ready release (basically not a beta) has associated with it a [GitHub Release](https://github.com/FakeItEasy/FakeItEasy/releases), a [Milestone](https://github.com/FakeItEasy/FakeItEasy/milestones), and a "Release Issue" which serves as a checklist for the release procedure. The GitHub Release, Milestone, and Issue for the next release are all created by targets in the `rakefile.rb` while releasing the current version of FakeItEasy.

## GitHub Release
The GitHub Release serves as an important public record of what went into the release. Generally this will be a list of fixed issues as well as thanks to any community members who've contributed (code, documentation, issues, significant discussion, whatever) to the release. It should be kept in "Draft" mode until the new package is released. We prefer to update the description of the Release as public-facing issues (e.g. bug fixes, features, or changes, but not refactoring or build improvements) are fixed and ready to be released in the next package. The body of the release will eventually become the release notes for the NuGet package.

