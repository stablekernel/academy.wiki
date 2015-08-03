### Pivotal Tracker / GitHub

0. Press start on a story in Pivotal Tracker (PT)
0. [Create a new branch](https://github.com/stablekernel/academy/wiki/Git-Cheatsheet)
0. [Commit logical chunks along the way](https://github.com/stablekernel/academy/wiki/Git-Cheatsheet#working-a-story) NOTE: Make sure to review your own code before committing it
0. With the last commit for the story, include `[Fixes/Finishes #99999999]` in your commit message so that the PT status will be automatically updated throughout it's remaining lifecycle
0. Create a [Pull Request](https://help.github.com/articles/using-pull-requests/) when story is complete and *you have tested it*
  0. Set the title to something short and descriptive
  0. Include a link to the PT story
  0. Include testing steps
  0. Find someone to own reviewing, testing and merging your branch.  (Typically the team lead)
  0. Finishing this PR is your highest priority above all new work

### Continuous Integration via Travis CI
* PRs and master are automatically built and tested here: https://magnum.travis-ci.com
* Build errors will be posted to #[project-name]-internal Slack room

### Publishing an Alpha release
* Update release notes in whatsnew file
* [Create a new tag](https://github.com/stablekernel/academy/wiki/Git-Cheatsheet#tagging-to-trigger-a-deployment) for the version to be published
* Tagged builds will automatically be published to either Google Play Alpha or Apple Test Flight
