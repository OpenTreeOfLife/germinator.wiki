Objective: make openjdk 8 work.

There are openjdk packages in the 'unstable' (i.e. bleeding edge) Debian, but not in any stable distributions.
We want to stick to stable distributions both because of QA and because security updates are made available sooner for stable distros vs. unstable.

Openjdk 8 has dependencies that are not met by wheezy (Debian 7), but are met by jessie (Debian 8).  So the first step is to upgrade.  After that we can install openjdk 8 from the unstable distribution.

I followed the instructions [here](https://www.debian.org/releases/stable/amd64/release-notes/ch-upgrading.en.html).  Logging in as admin:

Make sure wheezy is up to date:

    sudo apt-get update
    sudo apt-get upgrade

Changes sources lists to point to jessie packages:

    cd /etc/apt
    sudo sed -i.bak -e 's/wheezy/jessie/' sources.list
    cd sources.list.d
    sudo sed -i.bak -e 's/wheezy/jessie/' backports.list
    sudo apt-get upgrade

Preliminary upgrade:

    sudo apt-get update
    sudo apt-get upgrade
    ... Restart services during package upgrades without asking? y
    ... What do you want to do about modified configuration file grub? 2

Main part of upgrade (7 minutes):

    sudo apt-get dist-upgrade
    ... Disable SSH password authentication for root? y
    ... *** ssl.conf (Y/I/N/O/D/Z) [default=N] ? N
    ... some difficulty with SSLMutex when restarting apache ...

    sudo apt-get purge $(dpkg -l | awk '/^rc/ { print $2 }')

The instructions recommend upgrading the kernel, but I'm not doing that (now, at least).

Stackoverflow says "The SSLMutex has been Dropped after 2.2", so let's comment out that line.

    sudo nano /etc/apache2/mods-available/ssl.conf