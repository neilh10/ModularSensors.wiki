[Git meta info](https://github.com/neilh10/ModularSensors/wiki/git-meta-setup-process-refs) - 

#For every new GitBash window - Enable ssh-agent - not needed for Ubuntu/Linux

`$eval $(ssh-agent -s)`

`$ssh-add ~/.ssh/nhpinsp151210_rsa`   <may require pwd if setup>

#preparing for new repos - I usually give then an identifying extra characteristic - number or rev level
# Assuming already forked in your github
 
`$cd git `

`$mkdir envirodiy3`

`$cd envirodiy3`

`$git clone git@github.com:EnviroDIY/ModularSensors.git`

`$cd ModularSensors`

`$git checkout -b develop`

`MINGW64 ~/git/envirodiy3/ModularSensors (develop)`

`$git log -3`

<list of last submissions including magic number>

***
# Create a local repo as ref.
#Similar to above, but its a copy of your repo. I use it as a reference in MeldMerge. 

$cd git

$mkdir envirodiynh

$git clone git@github.com:neilh10/ModularSensors.git

$ cd  ModularSensors

git checkout develop

MINGW64 ~/git/envirodiynh/ModularSensors (develop)


***
# Create a working environment, in your Arduino tree, for code to be branched and compiled by your choice of tools

$cd "C:\Users\neilh77\Documents\Arduino\"

#first time

$mkdir env03

$git clone git@github.com:neilh10/ModularSensors.git

$cd ModularSensors

#to get here in new Git Bash shell

$cd "C:\Users\neilh77\Documents\Arduino\env03\ModularSensors"

$git remote -v

<list of origin sources>

#first time
$git remote add upstream git@github.com:EnviroDIY/ModularSensors.git

$git remote -v

$git fetch upstream

$git checkout develop

$git merge upstream/develop

$git log -3

#compare in whatever way you want that the two are similar.

meld  ~/git/envirodiy3/ModularSensors  ~/Documents/Arduino/env03/ModularSensors

#create your work flow branches - branches are quick and low cost, always create for your own work, and when ever you want to check someone else work. Look at git cmds for merge and stash.

#I use some form of unique 'XX' id as well, to be able to make variations 

$git checkout -b workXX_nanolevel    

<make your changes>

$git status   #see your changes

$git add .

$git commit -m "your comment eg blue moon on a sunday afternoon"

$git push origin workXX_nanolevel  #saved back on github

$git branch -u origin/workXX_nanolevel  # connected, so in future only need to do a 'git push'. Do it at every small success

***
# submodules  eg TinyGSM 

#submodules are great and a pain. Your point of view and choice. Not needed unless you have to do an update and want to PR back.  I try and have a standard source for the repo to be able to compare with about what a branch/PR has on it. Your methods maybe different. 

$cd ~/git/envirodiynh

$git clone git@github.com:neilh10/TinyGSM.git

$cd TinyGSM

$git remote add upstream git@github.com:EnviroDIY/TinyGSM.git

$git remote -v

origin  git@github.com:neilh10/TinyGSM.git (fetch)

origin  git@github.com:neilh10/TinyGSM.git (push)

upstream        git@github.com:EnviroDIY/TinyGSM.git (fetch)

upstream        git@github.com:EnviroDIY/TinyGSM.git (push)

$git pull upstream  # git@github.com:EnviroDIY/TinyGSM.git

$git merge upstream/master  

$git push   #from github.com:neilh10/TinyGSM.git

$cd ~/Documents/Arduino/env03/ModularSensors/examples/logging_to_EnviroDIY/lib

$git clone git@github.com:neilh10/TinyGSM.git

$cd TinyGSM

MINGW64 ~/Documents/Arduino/env03/ModularSensors/examples/logging_to_EnviroDIY/lib/TinyGSM (master)

$git checkout -b work_XX_nanolevel    

~/Documents/Arduino/env03/ModularSensors/examples/logging_to_EnviroDIY/lib/TinyGSM (work_tg_nanolevel)

$git add .

$git commit -m "support WiFi S6B no passwd"

$git push origin work_XX_nanolevel

$git branch -u origin/work_XX_nanolevel

***

#similarly kellerModbus

git clone git@github.com:neilh10/KellerModbus.git

git remote add upstream git@github.com:EnviroDIY/KellerModbus.git

git remote -v

cd ~/Documents/Arduino/env03/ModularSensors/examples/logging_to_EnviroDIY/lib

git clone git@github.com:neilh10/KellerModbus.git

git checkout -b work_XX_nanolevel    

<changes>

`git status`

`git add .`

`git commit -m "initial setup"`

`git push origin work_XX_nanolevel`

`git branch -u origin/work_XX_nanolevel`
