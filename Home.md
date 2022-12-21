# General
This page describes the brainstorming and development process of the project's progress.
Something changes in almost every editing session, because either things don't work as intended and I have to switch to alternatives, or new impulses lead me to decide on a different path after all.
So the whole thing has more of a diary character.
If you would like a compact summary of what has already been implemented or is currently being planned, please refer to the [abstract](https://github.com/Madasanya/framework_debian/wiki/1.-Abstract).

# Laptop

After my current laptop became slower and slower and I realized that 8GB RAM was no longer the best choice a few years ago, I decided to get a new one. After some research and tips from friends, I bought a [Framework Laptop](https://github.com/Madasanya/framework_debian/wiki/2.-Framework-Laptop).

# Distribution I
Since I'm currently working on security projects, I was pretty sure I'd take a look at Kali. But Arch has also been on the shortlist and originally a dual boot of these two distributions seemed good to me.

But the whole project should also bring me closer to Linux OS and deepen my knowledge here.
Since Kali is based on Debian, the decision was made to start one level lower in order to better understand dependencies and I've decided for a Debian installation.

After a few hours of research on Linux and the question of partitioning, I postponed the dual boot for the time being.
It seemed to make sense to me to get a distro running first and at least check whether my WIFI card was working.

At first it was supposed to be the latest Debian version (bullseye) with a graphical user interface.
However, there were various display errors (e.g. flickering within the window for WIFI/Bluethooth), which made further work uncomfortable.
Due to my lack of experience, I was not sure at this point whether it was due to the Debian version, the missing drivers or possibly defective hardware.

# WIFI I

Since I could not change/check the last two points, I decided to switch to Debian Buster in the hope that I would be able to continue working better with it.

Unfortunately, the error with the GUI was also present here and I started a new installation, this time with CLI.

Once done, I could not find my WIFI card with the 'iwconfig' command.
I initially put it down to the missing drivers and downloaded the appropriate .deb package for iwlwifi. After manually mounting my USB drive, I installed the package. A first small sense of achievement.

Nevertheless, the card was still not listed.
Various other commands were not installed and I couldn't really achieve much else either.

# Distribution II & WIFI II

In order to rule out hardware problems, I decided to take a small step in the direction of Ubuntu, as this installation is considered the most user-friendly according to my research.
Already during the installation, the WIFI Card was able to detect nearby networks.

I finished the installation, but my goal was not to give up on Debian (yet).
If I wanted a simple click-through solution, I could have stayed with Windows.

# Distribution III & WIFI III

A friend gave me the advice to [install the testing version of Debian](https://github.com/Madasanya/framework_debian/wiki/3.-Debian-Installation) (as of Q4 2022 bookworm) on a device as new as mine. As with the instabilities with the GUIs I wanted to continue with just the CLI and try to make the WIFI work.
I did a little bit more of research on how to do that and decided to follow one description that uses the network manager. I started to download it and also necessary dependencies. After installing everything and following the steps I could finally connect.

# Updating/Installing necessary packages and configuration

The next step was to update the '/etc/apt/sources.list' to no longer search from "CDROM" but to download the necessary upgrades from the respective Debian sites.
I also installed and set up sudo, vim and ssh, for example. Since I am already at a small level of customising, I also took the opportunity to make my terminal more visually appealing.

As with the instabilities with the GUIs I've decided to continue with just the CLI and try to install everything that I consider as necessary on my own. 
Not sure if this will work in the end, but the learnings I had so far from setting up the WIFI that way were so valuable to me, that I can't resist to continue that way.

At this point I am researching on what I can customize and what else except of a window manager I might need.

