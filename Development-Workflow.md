### Pivotal Tracker / GitHub

0. Press start on a story in PT
0. Create a branch to begin work on new story
  0. git checkout master (if new work depends on last branch, branch from there instead)
  0. git pull
  0. git checkout -b rh/story_description
0. Include [Fixes/Finishes #99999999] in your commit message to auto-update PivotalTracker
0. Create pull request when story is complete and *tested*
  0. Set title to something short and descriptive
  0. Add a link to the PT story in the description
  0. Add testing steps to the description
0. Find someone to own reviewing, testing and merging your branch

### Build Steps (Travis CI)
* Commit and push to GitHub
* PRs and master are built and tested here: https://magnum.travis-ci.com/stablekernel/[project-name-here]
* Build errors will be posted to #[project-name]-internal Slack room

### Publishing an Alpha release
* Update release notes in whatsnew file
* Create a new tag for the version to be published
* git tag v1.2 (or git tag -f v1.2 if tag already exists and you are moving it)
* git push origin v1.2 (or git push origin -f v1.2 if tag already exists and you are moving it)
* Tagged builds will automatically be published to either Google Play Alpha or Apple Test Flight
