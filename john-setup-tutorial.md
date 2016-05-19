This tutorial assumes you have a working version of John the Ripper installed and working on
your Ubuntu system. The tested John version is the "community-enhanced" 1.8.0 release. (Tutorial should be similar for Windows and other Linux systems. If you find 
issues, please report.)

### Example John build steps
At the time this tutorial was written, the following steps were done on an Ubuntu 14.04 LTS with
the version of John noted above.

    apt-get install build-essential libssl-dev
    apt-get install yasm libgmp-dev libpcap-dev libnss3-dev libkrb5-dev pkg-config
    apt-get install libopenmpi-dev openmpi-bin
    cd ~/john-1.8.0-jumbo-1/src
    ./configure --enable-mpi && make -s clean && make -sj4

You can test that this worked by running the following command.

    ../run/john --test=0 --format=cpu

Move the contents of the `run` directory to wherever you want the John binary to be stored.

    mkdir /usr/bin/jtr/
    mv ../run/* 

The next step is to change the john.conf file that is used with one that will allow Cracklord to
get status information from John.

* Change `Idle` to `Y`
* Change `Save` to `15`
* Change `LogCrackedPasswords` to `Y`

# Configure the John the Ripper Plugin
If you have installed Cracklord from the DEB files, then the section below is
not required as the DEB file copied these files into the right locations.

## From source setup
Assuming you are following the "install from source" tutorial, copy the following files.

    addgroup --system cracklord
    adduser --system --disabled-password --no-create-home --disabled-login cracklord
    chown -R cracklord:cracklord /etc/cracklord
    chown -R cracklord:cracklord /var/cracklord
    chmod -R 740 /var/cracklord
    chown -R cracklord:cracklord /var/log/cracklord
    chmod +rx /usr/bin/jtr/*.conf

## Edit Configuration Files
Edit the following configuration files to configure the John plugin

### /etc/cracklord/resourced.conf
Uncomment the `johndict` setting and configure the path to the johndict.conf plugin path. This
will likely not need to be changed if you used the DEB files or followed the "install from source" 
tutorial.

### /etc/cracklord/plugins/johndict.conf

* Change `binPath` to `/usr/bin/jtr/john`
* Add any dictionaries you want John to have access to in the `Name=Path` style
* * For example you might add `RockYou=/var/cracklord/dicts/rockyou.txt`


Now restart the resourced service `service cracklord-resourced restart` (If you are on Ubuntu)

