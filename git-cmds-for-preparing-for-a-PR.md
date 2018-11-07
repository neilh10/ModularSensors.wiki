Background [Git meta info](https://github.com/neilh10/ModularSensors/wiki/git-meta-setup-process-refs) - 

#For every new GitBash window - Enable ssh-agent - not needed for Ubuntu/Linux
$eval $(ssh-agent -s)  
$ssh-add ~/.ssh/<your_file>_rsa   #may require pwd if setup  

#preparing for new repos - I usually give then an identifying extra characteristic - number or rev level  
# Assuming already forked in your github  
 
$cd git  
$mkdir envirodiy3  
$cd envirodiy3  
$git clone git@github.com:EnviroDIY/ModularSensors.git  
$cd ModularSensors  
$git checkout -b develop  
`MINGW64 ~/git/envirodiy3/ModularSensors (develop)`  

$git log -3  
  #list of last submissions including magic number  

***
# Create a local repo  
#Similar to above, but its a copy of your repo. I use it as a reference in MeldMerge.  

$cd git  
$mkdir envirodiynh  
$git clone git@github.com:neilh10/ModularSensors.git  
$ cd  ModularSensors  
$ git checkout develop  #local repo by ensure its same as remote git@github.com:neilh10/ModularSensors.git   
`MINGW64 ~/git/envirodiynh/ModularSensors (develop)`  

***
# Create a working environment
#in your Arduino tree, for code to be branched and compiled by your choice of tools

$cd "C:\Users\userName\Documents\Arduino\"  
#first time  
$mkdir env03  
$git clone git@github.com:neilh10/ModularSensors.git  
$cd ModularSensors  
#to get here in new Git Bash shell  
$cd "C:\Users\userName\Documents\Arduino\env03\ModularSensors"  
$git remote -v  
  #list of origin sources  

#first time  
$git remote add upstream git@github.com:EnviroDIY/ModularSensors.git  
$git remote -v  
  list of origin sources  

$git fetch upstream  
$git checkout develop  
$git merge upstream/develop  
$git log -3  

#compare in whatever way you want that the two are similar.  

meld  ~/git/envirodiy3/ModularSensors  ~/Documents/Arduino/env03/ModularSensors  

#create your work flow branches - branches are quick and low cost, always create for your own work, and when ever you want to check someone else work. Look at git cmds for merge and stash.

#I use some form of unique 'XX' id as well, to be able to make variations   

$git checkout -b workXX_nanolevel    
   make your changes  

$git status   #see your changes  
$git add .  
$git commit -m "your comment eg blue moon on a sunday afternoon"  
$git push origin workXX_nanolevel  #saved back on github  
$git branch -u origin/workXX_nanolevel  # connected, so in future only need to do a 'git push'. Do it at every small success  

# ModularSensors\src changes
For changes to ModularSensors\src, these are not included directly in the build.  
[working with ModularSensors src ](https://github.com/neilh10/ModularSensors/wiki/working-with-ModularSensors-src)  

The platformio uses "lib_deps =" to gather the src.  
For a standard release it looks like this  
`lib_deps =  `  
`    EnviroDIY_ModularSensors@=0.16.1`  

This can be replaced by the source of where you want it to come from  
`lib_deps =`   
`    https://github.com/neilh10/ModularSensors#workXX_nanolevel`  

Assuming building and working in ModularSensors\examples\logging_to_EnviroDIY,   
the src is in ModularSensors\examples\logging_to_EnviroDIY\.piolibdeps\EnviroDIY_ModularSensors\src  
Copy the files into ModularSensors\examples\logging_to_EnviroDIY\lib\ModularSensors\...   
Modify, build and test them here. 
Changes can be seen with  
$git status    
Then when complete, merge them into the files ModularSensors\src and submit them back to git.  

# Merge changes
With an active development, changes in github.com:EnviroDIY/ModularSensors need to be updated and merge in to github.com:neilh10/ModularSensors.
Git is very good at this, and unless the exact same two lines are changed together it is usually very easy.  
Git calls this a 'conflict' and requires manual merging.
Normally the process in your own repo
$ git pull    #see https://www.git-scm.com/docs/git-pull

It can be a complex time to merge conflicts - and beyond this description here - but having the multiple repos, stages the changes and I've found allows me to compare and manage the changes to all merge together.  

***
# Submodule
[Submodule for TinyGSM](https://github.com/neilh10/ModularSensors/wiki/git-cmds-submodule-TinyGSM). Submodules are great and a pain. Your point of view and choice. Not needed unless you have to do an update and want to PR back.  I try and have a standard source for the repo to be able to compare with about what a branch/PR has on it. Your methods maybe different. 


***

#similarly kellerModbus  
$git clone git@github.com:neilh10/KellerModbus.git  
$git remote add upstream git@github.com:EnviroDIY/KellerModbus.git  
$git remote -v  
$cd ~/Documents/Arduino/env03/ModularSensors/examples/logging_to_EnviroDIY/lib  

$git clone git@github.com:neilh10/KellerModbus.git  
git checkout -b work_XX_nanolevel    
   changes  

$git status  
$git add .  
$git commit -m "initial setup"  
$git push origin work_XX_nanolevel  
$git branch -u origin/work_XX_nanolevel  
