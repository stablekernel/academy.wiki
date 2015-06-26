## Starting a new story

#### Ensure you are up to date with master
```
git checkout master
git pull
```

#### If standalone story: create a branch from master
```	
git checkout -b initials/story_name
```

#### If first story of epic: create an epic branch, then a story branch
```	
git checkout -b epic/epic_name
git checkout -b initials/story_name
```

#### Add and commit small logical units of work
```
git add -p
git commit -m "A message about what you did"
```

#### Or, commit all changes if it's one already logical unit
```
git commit -am "A message about what you did"	
```

#### Push to remote and create a PR when ready for review and/or merge
```
git push
```	

#### If conflicts prevent merge: get up to date with base branch and resolve conflicts
```
git rebase origin [branch name] 
[resolve conflicts]
git add <conflict files>
git rebase --continue (if needed)
[repeat until done]
git push -f
```
OR
```
git pull origin [branch name]
[resolve conflicts]
git add <conflict files>
git commit -m "Fixing merge issues"
git push
```
-(helpful hint: search for <<< in indicated files, open .pbxproj files in TextEdit)