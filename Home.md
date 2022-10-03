Note: Here is the official guide on how to install stock openpilot https://github.com/commaai/openpilot/wiki/Installing-openpilot <br><br>

This installation guide _will_ include stock openpilot as long as other forks and branches. Such as: <br>
openpilot e2e (Branch of stock openpilot), Sunny Pilot (Fork), Shane's Fork, and Dragon Pilot (Fork), and the e2e branches for each of those forks. 

<br>

# Installation:
Once you turn on your Comma 3 for the first time and connect it to the internet, it will display two options:

1. Dashcam mode (**DO NOT SELECT THIS**. This is NOT stock OpenPilot software, this is literally just dashcam mode, it will not do any driving)

2. **Custom Software** (This is what you want to select if you want to download stock OpenPilot (OP) Stock/E2E Long, Shane's Fork, SunnyPilot or DragonPilot (DP) ) <br><br>


Here are some of the fork options you can choose, these are the only ones I have tried so far:

(Type these URLs into the comma 3 “Custom Software” part) <br><br>

# Stock/Stable Forks:
### Stock OpenPilot: 
[openpilot.comma.ai](https://openpilot.comma.ai/)

### Stable SunnyPilot (Sunny Haibin):

&nbsp;&nbsp; Latest URL at the time of this post: [https://smiskol.com/fork/sunnyhaibin/0.8.14-prod-c3](https://smiskol.com/fork/sunnyhaibin/%3Cinsert_branch_name%3E)

&nbsp;&nbsp; Check their GitHub for the latest branch: https://github.com/sunnyhaibin/sunnypilot

&nbsp;&nbsp; There is a nice little explanation in the middle of their GitHub on how to format the URL for the latest branch.

### Stable Shane's Fork: 
https://smiskol.com/fork/sshane

### Stable DragonPilot: 
https://smiskol.com/fork/dp


<br><br>
# Not stock/Test/E2E Long Forks:
### OpenPilot E2E Long: 
https://installer.comma.ai/commaai/master-ci

### SunnyPilot E2E Long: 
https://smiskol.com/fork/sunnyhaibin/test-c3

### Shane's Fork E2E: 
Actually can't find the install URL for this one, so I have not tested it. I think it is: https://smiskol.com/fork/sshane/SA-master-e2e-long

### DragonPilot E2E: 
https://smiskol.com/fork/dp/release2_e2e
<br><br>
These forks and features will vary heavily on what car you have. I have a 2021 Toyota Highlander, so E2E is supported. You may or may not have full functionality on your car. You can check [The Official Coma Supported Vehicle Page](https://comma.ai/vehicles) for an idea of what Comma 3 can do for your car.
<br><br>

# How to find forks and branches yourself:<br>
I have listed above URLs for different forks (Sunny, Shan's, Dragon), and URLs for different branches (E2E Long) for the different forks. If you find yourself needing to get different branches or forks, you can use this part below to get the installation URL for whatever branch or fork you need.
<br>
## GitHubs:

### OpenPilot Github: 
https://github.com/commaai/openpilot

### SunnyPilot Github: 
https://github.com/sunnyhaibin/sunnypilot

### Shanes Fork Github: 
https://github.com/sshane/openpilot

### DragonPilot Github:
https://github.com/dragonpilot-community/dragonpilot

<br>
Go to any forks github, then you can search for specific branches: <br> 

How branch searching looks on github: <img src="https://preview.redd.it/cw90lsl4tir91.png?width=961&format=png&auto=webp&s=4619d8f2fb77d19de702c6de607dd59adbd87c16" alt="drawing" class = "center" width="300"/>

<br>

## Create your own URL for forks and Branches

All you have to do is go on the GitHub repository for any of the software (OP, Shanes, Sunny, DP)

and find the branches:

You will take the last part of the Github URL and add it to the installer URL:

<br>

### Github URL (OP Master-ci): 
https://github.com/commaai/openpilot/tree/master-ci

### Instal URL (OP Master-ci): 
https://installer.comma.ai/commaai/master-ci

### Github URL (DP E2E): 
https://github.com/dragonpilot-community/dragonpilot/tree/release2_e2e

### Install URL (DP E2E): 
https://smiskol.com/fork/dp/release2_e2e
<br>


To install a fork, you just need to type the installer URL + Fork Name:

`https://smiskol.com/fork/{insert fork name}`

To install the fork and branch, you will need to type the installer URL + Fork Name + Branch name:

`https://smiskol.com/fork/{insert fork name}/{insert branch name}`

<br><br>
### More Examples:

### Custom Fork only:

Shane's fork custom URL example: 
https://smiskol.com/fork/sshane

Dragon Pilot custom URL example: 
https://smiskol.com/fork/dp
<br>
### Custom fork + Branch:

Shane's Fork custom URL example: 

https://smiskol.com/fork/sshane/SA-master-e2e-long

Sunny Test-C3 branch custom URL example: 

https://smiskol.com/fork/sunnyhaibin/test-c3

The custom fork is 'sunnyhaibin' and the custom branch is 'test-c3'

Dragon Pilot E2E custom URL example:
 
https://smiskol.com/fork/dp/release2_e2e

This is Dragon Pilots 'E2E' fork, their latest stable fork (That doesn't include E2E is going to be a higher release number. Keep that in mind.)

<br><br>

Thanks for reading, if I have made any mistakes please kindly let me know. Thanks!
<br><br>


