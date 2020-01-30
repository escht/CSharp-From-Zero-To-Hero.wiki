For each assignment, update your repository with the new assignment branch.

## Visual Studio 
Adding your git credentials 
>Version Control<br>
>Registered Repositories

After you have forked a repository, copy the URL from your github.com (not the URL you forked from)
>Open Visual Studio and tap Version Control in the menubar<br>
>Checkout<br>
>In the Connect to Repository tab, paste in the URL where it says (git://)
>Checkout<br>

## Terminal
Go to your local repository of the current fork you want to update<br>
`$ cd <localrepository>`

`$ git checkout master`

`$ git fetch upstream`

`$ git merge upstream/master `

Fetch the homework branch<br>
`$ git fetch upstream <homeworkbranch>`

`$ git checkout <homeworkbranch>`

Update your remote repository (github)<br>
`$ git push origin`

## Visual Studio Cont.
Next, switch to the branch you want to work on.

Version Control > Manage branches and remotes > Remote sources > origin > select <homeworkbranch> track in local branch > Branches > Select the current <homeworkbranch> and tap Switch to Branch


***


Additional resources:
https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork