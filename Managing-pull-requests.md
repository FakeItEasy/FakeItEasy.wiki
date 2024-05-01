Pull requests must satisfy the following criteria in order to be merged:

* the PR must be from a branch in a user's fork which is a straight line of commits from `master` (no merges from other branches, including `master`)
* no micro commits. Any branches with micro commits should be squished to a sensible level so that each commit achieves a recognizable goal, e.g. a refactoring, the addition of a failing test, the implementation of the feature, etc.
* the pull request must build. Status is normally reported back to the PR from the CI build. If this does not happen, then the build server should be checked manually.
* all other points mentioned in https://github.com/FakeItEasy/FakeItEasy/blob/master/CONTRIBUTING.md should have been followed
* remember to thank contributors! They are the life blood of the project ;-).