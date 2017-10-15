Welcome to the byrd wiki!

To set up a computer ready to run all this, start with Ubuntu 16.04.3.
The examples below use a server called monster running with a user account called john.

## Setup SSH
    sudo apt-get install ssh

From another machine, use ssh-copy-id to install your public key:

    ssh-copy-id -i ~/.ssh/id_rsa john@monster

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

Following the guidelines at https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-using-the-repository

    sudo apt-get update
    ...
    sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
    ...
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    ...
    sudo add-apt-repository \
      "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
      $(lsb_release -cs) \
      stable"
    ...
    sudo apt-get update
    ...
    sudo apt-get install docker-ce
    ...

Finally, verify it's working by running the hello world container:

    sudo docker run hello-world

Perform the recommended post-install steps found at https://docs.docker.com/engine/installation/linux/linux-postinstall/#manage-docker-as-a-non-root-user

    sudo groupadd docker
    ... # this probably already exists
    sudo usermod -aG docker $USER
    ...
    sudo systemctl enable docker

Install docker-compose

    sudo apt install docker-compose
    ...

Generate an SSH keypair (leave the passphrase blank):

    ssh-keygen -t rsa -b 4096 -C "your-email@address.tld"

Upload the public key to your github account.

Clone this repository:

    cd
    git clone git@github.com:JimSpriggs/byrd.git

## Create an nzbget docker image

First create directories for config and downloads:

    sudo mkdir /media/nzbget
    sudo mkdir /media/downloads
    sudo chmod 777 /media/nzbget
    sudo chmod 777 /media/downloads

Run docker-compose to configure and bring up the image:

    docker-compose up -d

Now access the server via http://<server-ip-address>:6789
The initial username and password are nzbget / tegbzn6789

## Create a sabnzbd docker container image

    docker create --name=sabnzbd -v /home/john/byrd:/config -v /home/john/Downloads:/downloads -v /home/john/Downloads/incomplete:/incomplete-downloads -e PGID=1000 -e PUID=1000 -e TZ=Europe/London -p 8080:8080 -p 9090:9090 linuxserver/sabnzbd