# Cloning the repository

Cloning the repository is required so that you have a copy (i.e. clone) of the remote repository on your development machine. Within that cloned copy of the repository we will be making source changes, commiting and then pushing the back into the remote repository.

Execute the following in a command terminal
> cd C:\SDE\Code\Sites 
>
> git clone https://github.com/markash/mpashworth.git

![Clone project](https://res.cloudinary.com/yellowfire/image/upload/v1579632390/MPAshworth/00-Clone_project.png)

# Opening in Visual Studio Code

Visual Studio Code will be the Integrated Development Environment that we will use to perform the coding, building and publishing of the web site. It provide a variety of plug-ins to automate tasks and to integrate 3rd party applications into our development workflow.

Execute the following in the command terminal
> cd C:\SDE\Code\Sites
>
> code mpashworth

The preceding commands *changed the directory* to the `Sites` folder and then invoked the *code* executable which will open the *mpashworth* folder in Visual Studio Code.

![Visual Studio Code](https://res.cloudinary.com/yellowfire/image/upload/v1579632147/MPAshworth/00-Visual_Code_Folder.png)

# Opening the terminal in Visual Studio Code

The [https://gohugo.io/getting-started/quick-start/](Hugo Quick Start) guide makes use of the command line terminal to perform many of the actions on the web site. Visual Studio Code provides a terminal window where these commands can be executed and we can use the Git integration to perform commits and publish back to the Github repository.

Read the tutorial on opening the [https://code.visualstudio.com/docs/editor/integrated-terminal](Integrated Terminal) from the Visual Studio Code web site.

![Visual Code Terminal](https://res.cloudinary.com/yellowfire/image/upload/v1579633090/MPAshworth/00-Visual_Code_Terminal.png)

# Committing code changes

Once a piece of work is completed, it needs to be checked into the version control system (i.e. Github in this instance). The following command commits the code changes made the in the *mpashworth* folder to the local repository on the development machine.

From the terminal window execute the following to add all the files to the change list

> git add .

From the terminate window execute the following to commit the change with an appropriate commit message

> git commit -m "Initial commit"

Of course we could also use Visual Studio Code to perform the same action and to do this please have a look at the [https://code.visualstudio.com/Docs/editor/versioncontrol#_commit](Git commit entry) on the Visual Studio Code documentation.

![Git add](https://res.cloudinary.com/yellowfire/image/upload/v1579634406/MPAshworth/00-Visual_Code_Git_Add.png)

![Git commit](https://res.cloudinary.com/yellowfire/image/upload/v1579634406/MPAshworth/00-Visual_Code_Git_Commit.png)

# Pushing to the remote repository

Once the code is committed, the changes need to be pushed to the remote repository so that other developers and automated processed can fetch the latest code. 

From the terminal window execute the following to push the changes to the master branch

> git push origin master

![Git push](https://res.cloudinary.com/yellowfire/image/upload/v1579634406/MPAshworth/00-Visual_Code_Git_Push.png)

Have a look at the [https://code.visualstudio.com/docs/introvideos/versioncontrol](Youtube) video describing using Git within Visual Studio Code. 

# Viewing the changes in Github

Once the changes have been pushed to the master branch, it can be viewed on Github.

![Github Initial Checkin](https://res.cloudinary.com/yellowfire/image/upload/v1579634406/MPAshworth/00-Github_Initial_Checkin.png)








