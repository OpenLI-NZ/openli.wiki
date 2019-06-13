This page covers instructions that will help with installing OpenLI via the Debian / Ubuntu packages that we have created.

## Getting the packages
WAND maintains an (unofficial) Debian & Ubuntu apt repository on Bintray where we make packaged versions of our software available to the public.

To enable the OpenLI repository on Debian or Ubuntu, run the following commands:

    sudo apt-get install apt-transport-https curl
    echo "deb https://dl.bintray.com/wand/general $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/wand.list
    echo "deb https://dl.bintray.com/wand/libtrace $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/wand.list
    echo "deb https://dl.bintray.com/wand/OpenLI $(lsb_release -sc) main" | sudo tee -a /etc/apt/sources.list.d/wand.list
    curl --silent "https://bintray.com/user/downloadSubjectPublicKey?username=wand" | sudo apt-key add -
    sudo apt-get update


Now you should be able to install the packages for any of the OpenLI components using:

    sudo apt-get install openli-<component>

(where component is one of 'mediator', 'provisioner' or 'collector').

Now refer to the [[Configuration and Running OpenLI page|Configuring-and-Running-OpenLI]] for instructions on how to get your new OpenLI install up and running.