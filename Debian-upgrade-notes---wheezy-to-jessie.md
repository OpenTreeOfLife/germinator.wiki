Objective: make openjdk 8 work.

There are openjdk packages in the 'unstable' (i.e. bleeding edge) Debian, but not in any stable distributions.
We want to stick to stable distributions both because of QA and because security updates are made available sooner for stable distros vs. unstable.

Openjdk 8 has dependencies that are not met by wheezy (Debian 7), but are met by jessie (Debian 8).  So the first step is to upgrade.  After that we can install openjdk 8 from the unstable distribution.

## Upgrading to jessie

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

Some housekeeping

    sudo apt-get autoremove

The upgrade installs Apache 2.4, which is incompatible with Apache 2.2 in two important ways.

First, vhost configuration file names must now end in '.conf'.  So our 000-opentree symbolic link must be changed to 000-opentree.conf.  Similarly for the ssl vhost.

Second, the 'order', 'allow', and 'deny' directives are obsolete, and have been replaced by 'require'.  To allow access, say 'Require all granted', and to deny, say 'Require all denied'.  This affects all three of our vhost configuration files.

## Getting openjdk-8

We're going to add the debian unstable branch to /etc/apt/sources.list, but before doing so, we need to create an /etc/apt/preferences file that states our preference for stable packages over unstable ones.

(to be done)