This page covers instructions that will help with installing OpenLI via the Debian / Ubuntu packages that we have created.

## Getting the packages

Searchlight now hosts and maintains their own Debian & Ubuntu apt repositories where we make packaged versions of the OpenLI software (and its
dependencies) available to the public.

To enable the OpenLI repository on Debian or Ubuntu, run the following commands:

    sudo apt-get install apt-transport-https curl

    sudo rm -f /etc/apt/sources.list.d/wand-*.list         # only required if you're switching over from Cloudsmith, new users can skip this step

    DISTRO_CODENAME=$(lsb_release -sc)
    curl -fsSL https://packages.nz/repository-public-key.asc | sudo gpg --dearmor -o /etc/apt/keyrings/packages-nz.gpg
    echo "deb [signed-by=/etc/apt/keyrings/packages-nz.gpg] https://openli.packages.nz/openli-dependencies/debian ${DISTRO_CODENAME} main" | sudo tee /etc/apt/sources.list.d/openli-deps-packages-nz.list
    echo "deb [signed-by=/etc/apt/keyrings/packages-nz.gpg] https://openli.packages.nz/openli/debian ${DISTRO_CODENAME} main" | sudo tee /etc/apt/sources.list.d/openli-packages-nz.list
    sudo apt update

Previously, OpenLI packages were hosted on Cloudsmith. If you have previously been acquiring OpenLI from our Cloudsmith repositories, we recommend transitioning from the Cloudsmith repositories to the Searchlight instance described above. We will continue to upload new packages to Cloudsmith as they are released to continue supporting our long time users, but users should be aware that the uptime of the Cloudsmith repositories is not fully under our control.

Now you should be able to install the packages for any of the OpenLI components using:

    sudo apt-get install openli-<component>

(where component is one of 'mediator', 'provisioner' or 'collector').

Now refer to the [[Configuration and Running OpenLI page|Configuring-and-Running-OpenLI]] for instructions on how to get your new OpenLI install up and running.

You may also want to install the `libtrace4-tools` package to gain access to the `tracepktdump` tool, which is very handy for verifying your OpenLI deployment.
