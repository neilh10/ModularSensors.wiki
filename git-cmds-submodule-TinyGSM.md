submodules eg TinyGSM
#submodules are great and a pain. Your point of view and choice. Not needed unless you have to do an update and want to PR back. I try and have a standard source for the repo to be able to compare with about what a branch/PR has on it. Your methods maybe different.

$cd ~/git/envirodiynh

$git clone git@github.com:neilh10/TinyGSM.git

$cd TinyGSM

$git remote add upstream git@github.com:EnviroDIY/TinyGSM.git

$git remote -v

origin git@github.com:neilh10/TinyGSM.git (fetch)

origin git@github.com:neilh10/TinyGSM.git (push)

upstream git@github.com:EnviroDIY/TinyGSM.git (fetch)

upstream git@github.com:EnviroDIY/TinyGSM.git (push)

$git pull upstream # git@github.com:EnviroDIY/TinyGSM.git

$git merge upstream/master

$git push #from github.com:neilh10/TinyGSM.git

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