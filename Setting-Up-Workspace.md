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
* Open Quartus II
* Select `Open existing project`
* Find and open `minecraft_go/NIOS_II_System.qpf`

### Generating QSys
* Go to Tools/Qsys
* Open the file `minecraft_go/nios_system.qsys`
* Click on the Generation tab and click the Generate button
* Close Qsys after it completes

### Compiling the hardware
* Compile Quartus like you usually do (Processing -> Start Compilation)
* This will take 3-7 minutes

# Setting up software on Eclipse

### Importing the projects
* Open up Eclipse from Tools -> Nios II Software Build Tools for Eclipse
* Choose minecraft_go/software as the workspace directory

### Importing C Sources
* Click File -> Import
 * Expand `Nios II Software Build Tools Project`
 * Click `Import Custom Makefile for Nios II Software Build Tools Project`
 * Set the location to be `minecraft_go/software/mc_go`
 * Name the project `mc_go`

### Importing BSP
* Click File -> Import again
 * Expand `Nios II Software Build Tools Project`
 * This time, click `Import Nios II Software Build Tools Project`
 * Set the location to be `minecraft_go/software/mc_go_bsp`
 * Name the project `mc_go_bsp`

### Compiling
* Build the BSP by right clicking on mc_go_bsp -> Nios II -> Generate BSP
* (**this will probably fail, see below**) Compile the C code by right clicking on mc_go -> Build Project 

**If you run into errors with `alt_sys_init.c`, open up that file and change the #include!**  
For some reason, Quartus keeps autogenerating the wrong header. Change the following line:
```c
#include "Altera_UP_SD_Card_Avalon_Interface.h"
```
to
```c
#include "altera_up_sd_card_avalon_interface.h"
```
The lower-case will fix it.

# HEY DON'T DO THE FOLLOWING
* **DON'T SUBMIT `mc_go_bsp/alt_sys_init.c` INTO GIT**
* **DON'T SUBMIT `mc_go_bsp/settings.bsp` INTO GIT**

When you generate your BSP, these files will get changed with a timestamp. There's no way to gitignore these files. Just don't check them in with your commits.

