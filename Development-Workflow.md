### Pivotal Tracker / GitHub

0. Press start on a story in Pivotal Tracker (PT)
0. Create a new branch (see [Git Cheatsheet](https://github.com/stablekernel/academy/wiki/Git-Cheatsheet))
0. With the last commit for the story, include [Fixes/Finishes #99999999] in your commit message to so that the PT status will be automatically updated
0. Create a [Pull Request](https://help.github.com/articles/using-pull-requests/) when story is complete and *tested*
  0. Set the title to something short and descriptive
  0. Add a link to the PT story in the description
  0. Add testing steps to the description
  0. Find someone to own reviewing, testing and merging your branch.  (Typically the team lead)

### Continuous Integration via Travis CI
* PRs and master are automatically built and tested here: https://magnum.travis-ci.com/stablekernel/[project-name-here]
* Build errors will be posted to #[project-name]-internal Slack room

### Publishing an Alpha release
* Update release notes in whatsnew file
* Create a new tag for the version to be published
* git tag v1.2 (or git tag -f v1.2 if tag already exists and you are moving it)
* git push origin v1.2 (or git push origin -f v1.2 if tag already exists and you are moving it)
* Tagged builds will automatically be published to either Google Play Alpha or Apple Test Flight
