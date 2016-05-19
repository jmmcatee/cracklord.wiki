This guide will walk you through installing Cracklord from source code. This guide will
assume a few things. First, you have a functional Go setup with the ability to `go get` 
and `go build`. If this is not the clase, please see http://golang.org for more details
configuring an Go environment. Second, you have installed the base tools you wish to use
Cracklord plugins for such as oclHashcat or John-the-Ripper. Finally, for the time being,
we only include instructions to setup Cracklord as a deamon on recenty Ubunut version. 
(We are working on adding Debian and other distros.)


# Initial Setup
Create the following folders. Locations are suggestions only, just note to replace our 
recommendations with your choices in later steps.

    /etc/cracklord
    /var/cracklord/www
    /var/logs/cracklord


# Get the source code
Within a terminal, execute the command following commands to download the
latest code. This will place the code with your `GOPATH`. ($GOPATH/src/github.com/jmmcatee/cracklord)

    go get github.com/jmmcatee/cracklord/cmd/queued
    go get github.com/jmmcatee/cracklord/cmd/resourced


# Build the source code
(Note* You only need to complete the commands for the queued if you are installing the resource
on a different system. Additionally, you do not need to execute the queued commands on a system
where you are only going to run the resource.)

Execute the following commands to build the Queued and Resourced and drop the new binaries
into the /usr/bin folder. 

    go build -o /usr/bin/cracklord-queued github.com/jmmcatee/cracklord/cmd/queued
    go build -o /usr/bin/cracklord-resourced github.com/jmmcatee/cracklord/cmd/resourced 

If your user account cannot drop files into `/usr/bin` then create the files in your local directory
and `mv` them over with the sudo command.

    go build -o cracklord-queued github.com/jmmcatee/cracklord/cmd/queued
    go build -o cracklord-resourced github.com/jmmcatee/cracklord/cmd/resourced
    mv cracklord-queued /usr/bin/cracklord-queued
    mv cracklord-resourced /usr/bin/cracklord-resourced


# Configure the Queue
## Setting up necessary files
We now need to copy the configuration files related to the Queued deamon into the `/etc/cracklord`
folder.

    cp -r $GOPATH/src/github.com/jmmcatee/cracklord/build/queued/conf/* /etc/cracklord/

Now we need to copy the `web` directory into the `/var/cracklord/www` folder

    cp -r $GOPATH/src/github.com/jmmcatee/cracklord/web /var/cracklord/www/

If you are using a recent Ubuntu version, then you can now copy the init files for running
cracklord-queued as a deamon. 

    cp -r $GOPATH/src/github.com/jmmcatee/cracklord/build/queued/cracklord-queued.conf /etc/init

Reset the init system to load the new Cracklord service file. (need to run as root)

    initctl reload-configuration

## Generate the SSL/TLS certificates

The next step is generating the SSL/TLS certificates to allow for the web API endpoint to be loaded
and the Queued/Resourced RPC connection. Execute the following OpenSSL commands as root or under sudo.

Generate the SSL CA to sign all resources to allow authentication

    openssl genrsa -out /etc/cracklord/ssl/cracklord_ca.key 4096

Generate CA Certificate

    openssl req -x509 -new -nodes -key /etc/cracklord/ssl/cracklord_ca.key -days 1024 -out /etc/cracklord/ssl/cracklord_ca.pem -config /etc/cracklord/ssl/cracklord_ca_ssl.conf -batch

Generate QUEUED Key, Request, & Certificate

    openssl genrsa -out /etc/cracklord/ssl/queued.key 4096
    openssl req -new -key /etc/cracklord/ssl/queued.key -out /etc/cracklord/ssl/queued.csr -config /etc/cracklord/ssl/cracklord_queued_ssl.conf -batch
    openssl x509 -req -extensions client_server_ssl -extfile /etc/cracklord/ssl/cracklord_queued_ext.conf -in /etc/cracklord/ssl/queued.csr -CA /etc/cracklord/ssl/cracklord_ca.pem -CAkey /etc/cracklord/ssl/cracklord_ca.key  CAcreateserial -out /etc/cracklord/ssl/queued.crt -days 500

Remove requests and config files

    rm -r /etc/cracklord/ssl/*.csr

## Edit the configuration files

You will need to edit the Queue configuration files to match your system configuration.

### /etc/cracklord/queued.conf

Change any of the specified options to the folder you might have chosen. If you used the locations in
this tutorial, the file should work out of the box.

*If you are developing against Cracklord, then we would recommend changing the LogLevel to `Debug`.


# Configure the Resources

You will need to complete the steps in "Initial Setup," "Get the source code," and 
"Build the source code" on each system you plan to run a Resource on if you are not running
it on the same machine you configured the Queue on. You also will need to execute the following 
steps on each machine you are running a resource on.


## Setting up necessary files

We now need to copy the configuration files related to the Resource deamon into the `/etc/cracklord`
folder.

    cp -r $GOPATH/src/github.com/jmmcatee/cracklord/build/resourced/conf/* /etc/cracklord/

If you are using a recent Ubuntu version, then you can now copy the init files for running
cracklord-resourced as a deamon. 

    cp -r $GOPATH/src/github.com/jmmcatee/cracklord/build/resourced/cracklord-resourced.conf /etc/init

Reset the init system to load the new Cracklord service file. (need to run as root)

    initctl reload-configuration

## Generate the SSL/TLS certificates

The next step is generating the SSL/TLS certificates to allow for the web API endpoint to be loaded
and the Queued/Resourced RPC connection. Execute the following OpenSSL commands as root or under sudo.

Generate RESOURCED Key, Request, & Certificate

    openssl genrsa -out /etc/cracklord/ssl/resourced.key 4096
    openssl req -new -key /etc/cracklord/ssl/resourced.key -out /etc/cracklord/ssl/resourced.csr -config /etc/cracklord/ssl/cracklord_resourced_ssl.conf -batch
    openssl x509 -req -in /etc/cracklord/ssl/resourced.csr -CA /etc/cracklord/ssl/cracklord_ca.pem -CAkey /etc/cracklord/ssl/cracklord_ca.key -CAcreateserial -out /etc/cracklord/ssl/resourced.crt -days 500

Remove requests and config files

    rm -r /etc/cracklord/ssl/*.csr

### /etc/cracklord/resourced.conf
Change any of the specified options to the folder you might have chosen. If you used the locations in
this tutorial, the file should work out of the box with one exception. You will need to configure each
tool plugin you intend to run. Links to the setup instructions for each tool is provided below.

*If you are developing against Cracklord, then we would recommend changing the LogLevel to `Debug`.

## Setup Cracklord Tool Plugins
See the individual tool configurations steps below.

 * [John Setup Tutorial](john-setup-tutorial)
 * Others coming...