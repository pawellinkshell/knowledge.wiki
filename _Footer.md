# Git knowledge of work:

### Set-up SSH for git:
##### check first the list of SSH keys:
>ls -al ~/.ssh

##### if you have not any SSH key, so generate it:
>ssh-keygen

***

### Setting username and email:
> git config --global user.name "Pawel Linkshell"

> git config --global user.email "pawel.linkshell@gmail.com"

***

### Set core editor for git, `Sublime Text 3`:
> git config --global core.editor "subl -n -w"

***

### Oneline log
> git log --oneline

> git log -2 --oneline

***

### Clear already commited files, but included in `.gitignore`
#### First remove from index
> git rm --cached <file>

#### Re-add everything
> git add .

#### Commit, if anything changed. You should see only deletions
> git commit -m 'Message'

#### Udpate the remote
> git push origin master

***

### Ignore files locally without commiting ignore rules
just edit `.git/info/exclude`

***

### Show files ignored by `.gitignore`
> git status --ignored

***

### Using `meld` to see all modifications in the working directory
#### will show the working direcotry changes
> git difftool -t meld --dir-diff

#### will show the differences between 2 specific commits
> git difftool -t meld --dir-diff [COMMIT_A] [COMMIT_B]

***

### Return to previous commit
#### Temporarily jump back to that commit, detach your head with:
> git checkout [COMMIT]

#### To `roll back` to a previous commit while keeping the changes:
> git reset --soft [COMMIT]

#### To `roll back` to the `last` commit
> git reset --soft HEAD~

#### To permanently discard any changes made after a specific commit:
> git reset --hard [COMMIT]

#### To permanenty discard any changes made after the `last` commit:
> git reset --hard HEAD~

***

### Using `reflog` when you screw up the `rebase` command
#### To check history of whole commands and we can back to history by two options
> git reflog

#### 1) Now we can `checkout` into proper branch
> git checkout HEAD@{3} 

Now you create a new branch / delete the old one / try the rebase

#### 2) Direct reset to a point in your `reflog`, but only do this if you're 100% sure it's what you wany to do:
> git reset --hard HEAD@{3}

***

### Revert some existing commits
#### To revert existing commits, even those commits have been pushed to a remote repository
> git revert HEAD~1

> git push


***

### List and edit the current configuration
> git config --list

***

### Rebasing branch with running test
> 