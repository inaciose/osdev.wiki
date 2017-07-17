<pre>
# Add files (what to be tracked . all files)
git add .
# or (just one file)
git add README.md
</pre>
<pre>
# Commit changes (all the files)
git commit -m 'Initial readme file' -a
#or (just one)
git commit -m 'Initial readme file' README.md
</pre>
<pre>
# Send changes to server
git push origin [name_of_branch]
</pre>
<pre>
# Get updates from gitub (on repo base folder)
git pull origin [name_of_branch]
</pre>
<pre>
# There also the command
git fetch, but i dont understand it.
</pre>

After fork or create a clean project on github, e may copy it to your computer and maintain the information to copy the changes again to the github (or any other git servers)

<pre>
# Clone a git repository
git clone https://github.com/inaciose/minix.git
</pre>
<pre>
# In forks always start your modifications starting a branch
# Create a branch localy
git checkout -b [name_of_branch]
</pre>
<pre>
# Send the created branch to server (need login and password)
git push origin [name_of_branch]
</pre>
<pre>
# Select existing branch
git checkout [name_of_branch]
</pre>
<pre>
# List branches
git branch
</pre>
<pre>
# Get updates from gitub (on repo base folder)
git fetch
</pre>
<pre>
# Delete a branch on your local file system
git branch -d [name_of_branch]
</pre>
<pre>
# To force the deletion of local branch on your file system
git branch -D [name_of_branch]
</pre>
<pre>
# Delete the branch on github
git push origin :[name_of_branch]
</pre>
