# Git Workflow

This wiki will serve as a basic git tutorial alongside how git works in this project. [This repo](https://github.com/joshnh/Git-Commands) has a detailed description of many common git commands.

If you have not already, head to the [Getting Started](https://github.com/rileyjsumner/Bell-Magazine/wiki/Getting-Started) wiki. 

***

To start open a Terminal/cmd window and use the `cd` command to navigate to your projects root directory. You should have already cloned the project on your local machine. 

Whenever you are writing code, you should never be on the `master` branch. In most instances you will be on `test`. To find out what branch you are on type `git branch`. If you are not on `test`, type `git checkout test`. If this is the first type, you may see an error message. Instead, write `git checkout -b test`. 

Once you are on `test` you can begin to make changes. Head to the [issues page](https://github.com/rileyjsumner/Bell-Magazine/issues) to see things to work on for the project. 

Before working, you should run `git pull` in order to retrieve any changes that may have been made by another user. 

After making a change you should head to your command line window. Enter the command `git status` to see a summary of what changes you have made. If the list of changes matches what you expect it to be, you can now commit your changes. If you created any new files, you will need to use `git add [FILENAME]`.

Now, type `git commit -am "[MESSAGE]"`. In the message, type a short description of any changes you made, and add `#X` where X is the issue number you are currently working on.

Finally, run `git push` to push the changes to the remote repository. 
