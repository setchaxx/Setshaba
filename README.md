Command	Description
cd ~	Navigates to your home directory.
mkdir bwConfig	Creates a new directory named bwConfig.
cd bwConfig	Changes the current working directory to bwConfig.
nano config.txt	Opens the nano text editor to create and edit the config.txt file.
ls
# Configuration file for Big Wig Electronics
# Created by [Bapela Setshaba], [06 May 2026]
timeout=45
 List of Git Commands Used
After exiting nano, execute these commands in order within the bwConfig directory:
Command	Description
git init	Initializes a new Git repository in the current folder.
git add config.txt	Adds the file to the Git staging area.
git commit -m "Added config.txt with initial timeout setting for inventory management."	Saves the staged changes to the repository with a descriptive message.
git status	Displays the state of the working directory and the staging area.
git log	Shows the commit history for the repository.
