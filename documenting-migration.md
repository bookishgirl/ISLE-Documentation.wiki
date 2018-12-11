1st:
set-up single AWS server (m5 ...) with Ubuntu 1804
following install_on_ubuntu_1804.md

Install server prereqs YES
* as root:
* enable Universe repo
* update/upgrade apt-get and then install openssl git htop ntp wget curl nano apt-transport-https ca-certificates software-properties-common docker.io docker-compose

Created Islandora user and group
Setup SSH access

Created Docker group and added Islandora user to the group

Cloned ISLE repo to /opt directory

Certs installed

Now going through upgration.md






