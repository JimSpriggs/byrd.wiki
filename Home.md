Welcome to the byrd wiki!

To set up a computer ready to run all this, start with Ubuntu 16.04.3.

## Mount Synology Drives

First create some directories:

    sudo mkdir /media/medlar_movies
    sudo mkdir /media/medlar_tv
    sudo mkdir /media/medlar_music
    sudo mkdir /media/medlar_downloads
    sudo chmod -R 777 /media/medlar*

Install NFS client tools

    sudo apt-get install nfs-common

Edit /etc/fstab to mount remote drives onto these directories:

    medlar:/volume1/downloads    /media/medlar_downloads    nfs    auto    0    0
    medlar:/volume1/movies    /media/medlar_movies    nfs    auto    0    0
    medlar:/volume1/tv    /media/medlar_tv    nfs    auto    0    0
    medlar:/volume1/music    /media/medlar_music    nfs    auto    0    0

Also for good measure map medlar to 192.168.1.100 in /etc/hosts

    192.168.1.100   medlar

To apply the mounts:

    sudo mount -a

## Install Docker

