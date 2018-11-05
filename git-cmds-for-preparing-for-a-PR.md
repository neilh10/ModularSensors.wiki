[Git meta info](https://github.com/neilh10/ModularSensors/wiki/git-meta-setup-process-refs) - 

#For every new GitBash window - Enable ssh-agent - not needed for Ubuntu/Linux

`$eval $(ssh-agent -s)`

`$ssh-add ~/.ssh/nhpinsp151210_rsa`   <may require pwd if setup>

#preparing for new repos - I usually give then an identifying extra characterestic - number or rev level

`$cd git `

`$mkdir envirodiy3`

`$cd envirodiy3`

`$git clone git@github.com:EnviroDIY/ModularSensors.git`

`$cd ModularSesnsors`

`$git checkout -b develop`

`MINGW64 ~/git/envirodiy3/ModularSensors (develop)`

`$git log -3`

#---------------also similar to above

$cd git

mkdir envirodiynh;

$git clone git@github.com:neilh10/ModularSensors.git

$ cd  ModularSensors

git checkout develop

MINGW64 ~/git/envirodiynh/ModularSensors (develop)


***
$cd "C:\Users\neilh77\Documents\Arduino\"

#first time
$mkdir env03

$git clone git@github.com:neilh10/ModularSensors.git

$cd ModularSensors

#to get here in new PowerShell

$cd "C:\Users\neilh77\Documents\Arduino\env03\ModularSensors"

git remote -v

#first time
$git remote add upstream git@github.com:EnviroDIY/ModularSensors.git

$git remote -v

$git fetch upstream

$git checkout develop

$git merge upstream/develop

$git log -3

meld  ~/git/envirodiy3/ModularSensors  ~/Documents/Arduino/env03/ModularSensors

$git checkout -b workXX_nanolevel    

<changes>

$git status

$git add .

$git commit -m "initial setup"

$git push origin workXX_nanolevel

$git branch -u origin/workXX_nanolevel

***
#submodules  eg TinyGSM 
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
