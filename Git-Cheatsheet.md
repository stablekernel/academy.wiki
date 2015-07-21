## Starting a new story

NOTE: "<<>>" is used to denote a variable value

#### Ensure you are up to date with master
```
git checkout master
git pull
```

#### If standalone story: create a branch from master
```	
git checkout -b <<initials>>/<<story_description>>
```

#### If first story of epic: create an epic branch, then a story branch
```	
git checkout -b epic/<<epic_name>>
git checkout -b <<initials>>/<<story_description>>
```

## Working a story

#### Add and commit small logical units of work
```
git add -p
git commit -m "[Finishes #<<story_id>>] <<A message about what you did>>"
```

#### Push to remote and create a PR when ready for review and/or merge
```
git push
```	

#### If conflicts prevent merge with base, get up to date with base and resolve conflicts
```
git rebase origin <<branch name>>
(resolve any conflicts)
git add <<conflicted file>>
git rebase --continue (if needed)
(repeat until done)
git push -f
```
OR
```
git pull origin <<branch name>>
(resolve conflicts)
git add <<conflict file>>
git commit -m "Fixed merge conflicts"
git push
```

## Tagging to trigger a deployment
```
git checkout master
git pull
git tag -f <<version number (ex: v2.1)>>
git push origin -f <<version number>>
```