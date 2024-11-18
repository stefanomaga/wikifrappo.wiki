# COMMAND LINE

## Force

Just do:

    git push origin <your_branch_name> --force

or if you have a specific repo:

    git push https://git.... --force

> This will delete your previous commit(s) and push your current one.

> It may not be proper, but if anyone stumbles upon this page, thought they might want a simple solution...

**Short flag**
Also note that `-f` is short for `--force`, so

    git push origin <your_branch_name> -f

will also work.

[How do I properly force a Git push?](https://stackoverflow.com/questions/5509543/how-do-i-properly-force-a-git-push)

# SOURCETREE

## Credentials Problem

1. then try going to **Tools** --> **Options** --> **Git** (Tab).  
2. At the bottom of the page, see the button **"Update Embedded Git"**.  
3. Click this and it will do an update of the embedded Git version.  
4. You will see the version number change.
5. I then closed Source Tree and restarted it.  
6. The next update (Pushed a new tag), I did, it asked me for my credentials.  

All has been good since.

[Sourcetree has invalid credentials but cannot clear / reset them. where are they stored?](https://community.atlassian.com/t5/Sourcetree-questions/Sourcetree-has-invalid-credentials-but-cannot-clear-reset-them/qaq-p/753478)


* Selecting the **'manager'** radio button and checking the checkbox **'Always use this from now on'** worked for me. 

Now, I am not facing any problems in any of the Git accounts.

[Credential Helper Selector won't stop popping up and crashing source tree](https://community.atlassian.com/t5/Sourcetree-questions/Credential-Helper-Selector-won-t-stop-popping-up-and-crashing/qaq-p/1820192)