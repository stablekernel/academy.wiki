Committing work:
	
	git commit -am "A message about what you did"
	git push	

Starting work on a new story; new branch process:

	# Ensure you are up to date
	git checkout master
	git pull
	
	# Create new branch and create it on the server
	
	git checkout -b initials/title
	git push -u origin initials/title
		
Keeping up to date/before pull request, merge process:

	# Bring in changes from master branch
	git pull origin master
		
	# If there are any conflicts...
	- Resolve any conflicts; (helpful hint: search for <<< in indicated files, open .pbxproj files in TextEdit)
	
	# Add all files that changed during merging of conflicts
	git add <conflict files>
	git commit -m "Fixing merge issues"
		
	# Finalize merge
	git push
	
	
	