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

# Stock/Stable options:
### Stock OpenPilot: [openpilot.comma.ai](https://openpilot.comma.ai/)

### Stable SunnyPilot (Sunny Haibin):

&nbsp;&nbsp; Latest URL at the time of this post: [https://smiskol.com/fork/sunnyhaibin/0.8.14-prod-c3](https://smiskol.com/fork/sunnyhaibin/%3Cinsert_branch_name%3E)

&nbsp;&nbsp; Check their GitHub for the latest branch: https://github.com/sunnyhaibin/sunnypilot

&nbsp;&nbsp; There is a nice little explanation in the middle of their GitHub on how to format the URL for the latest branch.

### Stable Shane's Fork: https://smiskol.com/fork/sshane

### Stable DragonPilot: https://smiskol.com/fork/dp


<br><br>
# Not stock/Test/E2E Long:
### OpenPilot E2E Long: https://installer.comma.ai/commaai/master-ci

### SunnyPilot E2E Long: https://smiskol.com/fork/sunnyhaibin/test-c3

### Shane's Fork E2E: Actually can't find the install URL for this one, so I have not tested it. I think it is: https://smiskol.com/fork/sshane/SA-master-e2e-long

### DragonPilot E2E: https://smiskol.com/fork/dp/release2_e2e

These forks and features will vary heavily on what car you have. I have a 2021 Toyota Highlander, so E2E is supported. You may or may not have full functionality on your car. You can check [The Official Coma Supported Vehicle Page](https://comma.ai/vehicles) for an idea of what Comma 3 can do for your car.



How to find forks and branches yourself:
I have listed above URLs for different forks (Sunny, Shan's, Dragon), and URLs for different branches (E2E Long) for the different forks. If you find yourself needing to get different branches or forks, you can use this part below to get the installation URL for whatever branch or fork you need.

GitHubs:

OpenPilot: https://github.com/commaai/openpilot

SunnyPilot: https://github.com/sunnyhaibin/sunnypilot

Shanes Fork: https://github.com/sshane/openpilot

DragonPilot: https://github.com/dragonpilot-community/dragonpilot



All you have to do is go on the GitHub repository for any of the software (OP, Shanes, Sunny, DP)

and find the branches:

You will take the last part of the Github URL and add it to the installer URL:



Github URL (OP Master-ci): https://github.com/commaai/openpilot/tree/master-ci

Instal URL (OP Master-ci): https://installer.comma.ai/commaai/master-ci

Github URL (DP E2E): https://github.com/dragonpilot-community/dragonpilot/tree/release2_e2e

Install URL (DP E2E): https://smiskol.com/fork/dp/release2_e2e



[How branch finding looks on GitHub](https://preview.redd.it/cw90lsl4tir91.png?width=961&format=png&auto=webp&s=4619d8f2fb77d19de702c6de607dd59adbd87c16)

To install a fork, you just need to type the installer URL + Fork Name:

https://smiskol.com/fork/{insert fork name}
To install the fork and branch, you will need to type the installer URL + Fork Name + Branch name:

https://smiskol.com/fork/{insert fork name}/{insert branch name}
More Examples:

Custom Fork only:

Shane's fork: https://smiskol.com/fork/sshane

Dragon Pilot: https://smiskol.com/fork/dp

Custom fork + Branch:

Shane's Fork: https://smiskol.com/fork/sshane/SA-master-e2e-long

Sunny Test-C3 branch: https://smiskol.com/fork/sunnyhaibin/test-c3

The custom fork is 'sunnyhaibin' and the custom branch is 'test-c3'

Dragon Pilot E2E: https://smiskol.com/fork/dp/release2_e2e

This is Dragon Pilots 'E2E' fork, their latest stable fork (That doesn't include E2E is going to be a higher release number. Keep that in mind.)



Thanks for reading, if I have made any mistakes please kindly let me know. Thanks!



My Reviews on some of the Forks/Branches:
I drive a 2021 Toyota Highlander, here is my review for everything so far (I have put around 200 Miles on the Comma 3 so far while testing out all the branches). I don't have the best experience with everything, I am a complete newbie, but I am learning.

Stock OpenPilot VS TSS 2.5+
(Toyota Safety Sense 2.5+) (I think that's what's in the 2021 Highlander)

Pros of Stock OP:

Compared to Toyota TSS2.5+ ( I think that's what's in the Highlander), Stock OpenPilot on the Comma 3 is just insanely better in every single way. Their is no swaying back and fourth in the lanes, especially on the highway. Stock OP does very well in the city, it doesn't lose the lanes every time you cross an intersection like TSS 2.5+ does. OP just goes and goes, sometimes it will enter weird lanes when the lanes split, but otherwise it's very solid.

Cons of Stock OP:

The following distance on the highway is way too long for me, it drives too far back and people get mad. (This issue can be fixed with other forks as I will explain later on in the post).



Stable Shanes Fork:
This, along with Sunny Pilot are my favorite stable branches (My absolute favorite branch is E2E Long Sunny Pilot).

With Shanes fork, you can control following distance and it is amazing. It's also very smooth even at fasts speeds on the highway and on the curves of the highway (Which TSS 2.5+ has problems with). There are other features, but I won't get into those until I have some more time with them. This is a solid choice for daily driving.



Stable Sunny Pilot:
Sunny Pilot is also really good, very comparable to Shanes fork, it also is insanely smooth and very good on the highway. I literally don't touch the wheel for hours on end.



My favorite branches E2E Long:
Test/E2E long branches, they are insanely cool.

DISCLAIMER: DO NOT THINK THIS WILL WORK PERFECTLY OR GOOD AT ALL. KEEP AND MAINTAIN CONTROL ABILITY AT ALL TIMES.

These have actually blown my friends and my minds. This will handle curves, stop lights/traffic lights, and stop signs.

OpenPilot E2E: I haven't had too much time with this one, but I didn't like it too much. It was too slow on regular drives, but it did stop at stop signs and lights.

Sunny E2E: This one is the best, you can toggle ACC Long and E2E Long. I love this because on the highway I use ACC Long, this is fast and handles curves nicely. I use E2E Long when I am on a strip of road with a lot of lights and stop signs. I also used this in the mountains and it slowed down and took sharp curves very nicely. You can also control the following distance with your cars steering wheel button (Same as stock sunny and shanes fork)

This is the branch I will be using probably for a long time now. I will keep testing the other branches to make better reviews and YouTube Videos (I don't have any out right now).








































































































































