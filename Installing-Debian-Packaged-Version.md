This page covers instructions that will help with installing OpenLI via the Debian / Ubuntu packages that we have created.

## Getting the packages
WAND maintains an (unofficial) Debian & Ubuntu apt repository on Cloudsmith where we make packaged versions of our software available to the public.

To enable the OpenLI repository on Debian or Ubuntu, run the following commands:

    sudo apt-get install apt-transport-https curl
    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libwandio/cfg/setup/bash.deb.sh' | sudo -E bash
    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libwandder/cfg/setup/bash.deb.sh' | sudo -E bash
    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libtrace/cfg/setup/bash.deb.sh' | sudo -E bash
    curl -1sLf 'https://dl.cloudsmith.io/public/wand/openli/cfg/setup/bash.deb.sh' | sudo -E bash
    sudo apt-get update

Now you should be able to install the packages for any of the OpenLI components using:

    sudo apt-get install openli-<component>

(where component is one of 'mediator', 'provisioner' or 'collector').

Now refer to the [[Configuration and Running OpenLI page|Configuring-and-Running-OpenLI]] for instructions on how to get your new OpenLI install up and running.


### Legacy Bintray Repositories

Prior to the 1.0.6 release, we used Bintray to host our package repositories. We prefer that new users use our Cloudsmith repositories instead, but will continue to upload new releases to the Bintray repositories to ensure that anyone who started using OpenLI before 1.0.6 can remain up-to-date.

For historical reasons, the commands to configure the Bintray repositories are given below (but again, try to use the Cloudsmith instructions above instead!):

    sudo apt-get install apt-transport-https curl
    echo "deb https://dl.bintray.com/wand/general $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/wand.list
    echo "deb https://dl.bintray.com/wand/libtrace $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/wand.list
    echo "deb https://dl.bintray.com/wand/OpenLI $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/wand.list
    curl --silent "https://bintray.com/user/downloadSubjectPublicKey?username=wand" | sudo apt-key add -
    sudo apt-get update