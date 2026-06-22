This page covers instructions that will help with installing OpenLI via the RPMs that we have created for Linux distributions based on Red Hat (i.e. RHEL, Alma Linux and Rocky Linux).

Searchlight now hosts and maintains their own RPM package repositories where we make packaged versions of the OpenLI software (and its
dependencies) available to the public.

Previously, OpenLI packages were hosted on Cloudsmith. If you have previously been acquiring OpenLI from our Cloudsmith repositories, we recommend transitioning from the Cloudsmith repositories to the Searchlight instance. We will continue to upload new packages to Cloudsmith as they are released to continue supporting our long time users, but please note that the uptime of the Cloudsmith repositories is not fully under our control.

To enable the OpenLI repository on a Red Hat distribution, run the following commands:
    
    # First remove any references to the old cloudsmith repositories
    sudo rm /etc/yum.repos.d/wand-*.repo

    DISTRO_SUFFIX=$(rpm --eval '%{dist}' | tr -d '.')
    DISTRO_VERSION=$(echo "$DISTRO_SUFFIX" | tr -d -c '0-9')

    sudo -E dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-${DISTRO_VERSION}.noarch.rpm
    sudo /usr/bin/crb enable

    cat << EOF > /tmp/packages-nz-openli.repo
    [openli]
    name=OpenLI Repository from packages.nz
    baseurl=https://openli.packages.nz/redhat/${DISTRO_SUFFIX}/x86_64/
    enabled=1
    gpgcheck=1
    repo_gpgcheck=1
    gpgkey=https://packages.nz/repository-public-key.asc

    [openlideps]
    name=OpenLI Dependencies Repository from packages.nz
    baseurl=https://openli.packages.nz/openli-dependencies/redhat/${DISTRO_SUFFIX}/x86_64/
    enabled=1
    gpgcheck=1
    repo_gpgcheck=1
    gpgkey=https://packages.nz/repository-public-key.asc
    EOF

    sudo mv /tmp/packages-nz-openli.repo /etc/yum.repos.d/




## Package Installation

### Centos / RHEL / Rocky Linux / Alma Linux

NOTE: CentOS Stream is not currently supported by OpenLI.
  
After enabling the repository using the instructions above, you should be able to install the packages for any of the OpenLI components using:

    sudo dnf install openli-<component>

where component is one of `mediator`, `provisioner` or `collector`.

Now refer to the [[Configuration and Running OpenLI page|Configuring-and-Running-OpenLI]] for instructions on how to get your new OpenLI install up and running.

You may also want to install the `libtrace4-tools` package to gain access to the `tracepktdump` tool, which is very handy for verifying your OpenLI deployment.

### Fedora

Pre-built binary packages for Fedora are no longer built for OpenLI, by default. If this is an issue for you, please let us know by creating an issue on this repository.