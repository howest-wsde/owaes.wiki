#Configuring a remote for a fork
List the current configured remote repository for your fork.<br>
`git remote -v`<br>

Specify a new remote _upstream_ repository that will be synced with the fork.<br>
`git remote add upstream https://github.com/owaes/owaes.git`<br>
&nbsp;&nbsp;or<br>
`git remote add upstream git@github.com:owaes/owaes.git`<br>

Now you should have two extra entries in your configured remote list (`git remote -v`).
* upstream <url> (fetch)
* upstream <url> (push)<br>

#Syncing a fork
Fetch from upstream<br>
`git fetch upstream`<br>

Be sure to checkout the right branch for the merge!<br>
`git checkout 0-work`<br>

Merge upstream/0-work into origin/0-work (current branch)<br>
`git merge upstream/0-work`<br>

Conflicts might happen during the merge.