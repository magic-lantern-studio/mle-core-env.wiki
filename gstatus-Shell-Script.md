**gstatus.sh** is a useful shell script to inspect the git status of the Magic Lantern repositories. It will tell you whether there are pending changes that need to be committed.

This script needs to be executed from the directory where the git repos have been cloned (e.g. GithubMagicLantern).

>[!Note]
> Tip: use "ssh-add ~/.ssh/id_rsa" to add your SSH key to the ssh-agent so
> you don't have to give your passphrase every time "git diff" in invoked.