These scripts are used to stage the Magic Lantern host development environment using links. The **MLE_HOME** environment variable must be referencing a valid directory. The staging script is executed when setting up the Magic Lantern build environment.

These links should be created in order for the batch Makefiles to work.

# Linux Staging

The **stagemle.sh** script is used on the Linux platform to create a symbolic link from the MLE_HOME directory back to the git repositories for each module (e.g. GithubMagicLantern).

# Windows Staging

The **stagemle.bat** script is used on the Windows platform to create a link from the MLE_HOME directory back to the git repositories for each module (e.g. GithubMagicLantern).

The script must be executed as _**Administrator**_.