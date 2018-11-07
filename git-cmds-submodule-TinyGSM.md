#I create a local standard source for the repo and the working repo to compare with about what a branch/PR has on it. Your methods maybe different.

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

#When Accepted - update local repos  
$cd git/envirodiynh/TinyGSM  
$git pull upstream master  
$ git push 
$ git log -2  
commit 8031d3b3ce6dc283fb16bbf6a6c0792ab6023c17 (HEAD -> master, upstream/master, origin/master, origin/HEAD)  
Merge: f0ae66b 82b7457  
Author: Sara Damiano <sdamiano@stroudcenter.org>  
Date:   Wed Nov 7 12:39:52 2018 -0500  
    Merge pull request #19 from neilh10/work_tg_nanolevel  
    support WiFi S6B no passwd  

commit 82b7457aceed6cc2716c6b25bc191a38f40708e2 (origin/work_tg_nanolevel)  
Author: neil hancock <neilh20+github140819@biomoniotrs.com>  
Date:   Mon Nov 5 11:55:08 2018 -0800  
    support WiFi S6B no passwd  

meld-merge to compare pulled git/envirodiynh/TinyGSM    OR view changes on host eg from the log
https://github.com/EnviroDIY/TinyGSM/commit/8031d3b3ce6dc283fb16bbf6a6c0792ab6023c17  

$cd ~/Documents/Arduino/env03/ModularSensors/examples/logging_to_EnviroDIY/lib/TinyGSM 
$ git checkout master
MINGW64 ~/Documents/Arduino/env03/ModularSensors/examples/logging_to_EnviroDIY/lib/TinyGSM (master)  
$ git pull
meld-merge to compare pulled git/envirodiynh/TinyGSM
# when verified  
$git branch  
*master  
 work_tg_nanolevel  
$git branch -d work_tg_nanolevel  
$git push origin --delete work_tg_nanolevel  #deletes remote - hey! strange syntax but sort of works  

#Now delete whole submodule if not needed  
