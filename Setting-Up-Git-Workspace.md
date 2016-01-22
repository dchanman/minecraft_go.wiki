# Clone the repo from master
There's been huge changes since Thursday January 22. Re-pull a fresh copy of master. 

You can try these commands:

**NOTE THAT THIS WILL ERASE ALL WORK YOU HAVE ON MASTER.** You should save your work onto a different branch just in case.
```
git fetch
git checkout master
git branch master-backup
git reset --hard origin/master
```

If you run the above 4 commands, your previous work would be saved on a local branch called `master-backup`. Your local `master` branch will be now up to date

# Setting up hardware on Quartus II

### Importing the project
* Open existing project
* Find and open `minecraft_go_hw/NIOS_II_System.qpf`

### Generating QSys
* Go to Tools/Qsys
* Open the file `minecraft_go_hw/nios_system.qsys`
* Click on the Generation tab and click the Generate button
* Close Qsys after it completes

### Compiling the hardware
* Compile Quartus like you usually do (Processing -> Start Compilation)
* This will take 3-7 minutes