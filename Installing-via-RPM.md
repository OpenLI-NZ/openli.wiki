This page covers instructions that will help with installing OpenLI via the RPMs that we have created for Centos / RHEL / Fedora.

## Package Installation

### Centos / RHEL

NOTE: only Centos 7 and Centos 8 are currently supported by OpenLI.

Run the following commands:

    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libwandio/cfg/setup/bash.rpm.sh' | sudo -E bash
    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libwandder/cfg/setup/bash.rpm.sh' | sudo -E bash
    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libtrace/cfg/setup/bash.rpm.sh' | sudo -E bash
    curl -1sLf 'https://dl.cloudsmith.io/public/wand/openli/cfg/setup/bash.rpm.sh' | sudo -E bash

    rpm --import https://packagecloud.io/rabbitmq/rabbitmq-server/gpgkey
    curl -s https://packagecloud.io/install/repositories/rabbitmq/rabbitmq-server/script.rpm.sh | sudo bash
    curl -s https://packagecloud.io/install/repositories/rabbitmq/erlang/script.rpm.sh | sudo bash

For Centos 7, you'll also need to run the following:

    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm


For Centos 8, do the following instead:

    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm

   
Now you should be able to install the packages for any of the OpenLI components using:

    sudo yum install openli-<component>

where component is one of `mediator`, `provisioner` or `collector`.

Now refer to the [[Configuration and Running OpenLI page|Configuring-and-Running-OpenLI]] for instructions on how to get your new OpenLI install up and running.

### Fedora

Run the following commands:

    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libwandio/cfg/setup/bash.rpm.sh' | sudo -E bash
    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libwandder/cfg/setup/bash.rpm.sh' | sudo -E bash
    curl -1sLf 'https://dl.cloudsmith.io/public/wand/libtrace/cfg/setup/bash.rpm.sh' | sudo -E bash
    curl -1sLf 'https://dl.cloudsmith.io/public/wand/openli/cfg/setup/bash.rpm.sh' | sudo -E bash
    
    rpm --import https://packagecloud.io/rabbitmq/rabbitmq-server/gpgkey
    curl -s https://packagecloud.io/install/repositories/rabbitmq/rabbitmq-server/script.rpm.sh | sudo bash
    curl -s https://packagecloud.io/install/repositories/rabbitmq/erlang/script.rpm.sh | sudo bash

**Warning:** the RabbitMQ repository may not always be up to date with the latest version of Fedora, especially if a new Fedora has been released recently.

Now you should be able to install the packages for any of the OpenLI components using:

    sudo dnf install -y libtrace-devel
    sudo dnf install openli-<component>

where component is one of `mediator`, `provisioner` or `collector`.

Now refer to the [[Configuration and Running OpenLI page|Configuring-and-Running-OpenLI]] for instructions on how to get your new OpenLI install up and running.

### Legacy Bintray Repositories

Prior to the 1.0.6 release, we used Bintray to host our package repositories. We prefer that new users use our Cloudsmith repositories instead, but will continue to upload new releases to the Bintray repositories to ensure that anyone who started using OpenLI before 1.0.6 can remain up-to-date.

For historical reasons, the commands to configure the Bintray repositories are given below (but again, try to use the Cloudsmith instructions above instead!):


### Centos 7, 8

    cat << EOF > /etc/yum.repos.d/bintray-wand-general-rpm.repo
    #bintray-wand-general-rpm - packages by wand from Bintray
    [bintray-wand-general-rpm]
    name=bintray-wand-general-rpm
    baseurl=https://dl.bintray.com/wand/general-rpm/centos/\$releasever/\$basearch/
    gpgkey=https://bintray.com/user/downloadSubjectPublicKey?username=wand
    gpgcheck=0
    repo_gpgcheck=1
    enabled=1
    EOF

    cat << EOF > /etc/yum.repos.d/bintray-wand-libtrace-rpm.repo
    #bintray-wand-libtrace-rpm - packages by wand from Bintray
    [bintray-wand-libtrace-rpm]
    name=bintray-wand-libtrace-rpm
    baseurl=https://dl.bintray.com/wand/libtrace-rpm/centos/\$releasever/\$basearch/
    gpgkey=https://bintray.com/user/downloadSubjectPublicKey?username=wand
    gpgcheck=0
    repo_gpgcheck=1
    enabled=1
    EOF

    cat << EOF > /etc/yum.repos.d/bintray-wand-openli-rpm.repo
    #bintray-wand-openli-rpm - packages by wand from Bintray
    [bintray-wand-openli-rpm]
    name=bintray-wand-openli-rpm
    baseurl=https://dl.bintray.com/wand/OpenLI-rpm/centos/\$releasever/\$basearch/
    gpgkey=https://bintray.com/user/downloadSubjectPublicKey?username=wand
    gpgcheck=0
    repo_gpgcheck=1
    enabled=1
    EOF


### Fedora

    cat << EOF > /etc/yum.repos.d/bintray-wand-general-rpm.repo
    #bintray-wand-general-rpm - packages by wand from Bintray
    [bintray-wand-general-rpm]
    name=bintray-wand-general-rpm
    baseurl=https://dl.bintray.com/wand/general-rpm/fedora/\$releasever/\$basearch/
    gpgkey=https://bintray.com/user/downloadSubjectPublicKey?username=wand
    gpgcheck=0
    repo_gpgcheck=1
    enabled=1
    EOF

    cat << EOF > /etc/yum.repos.d/bintray-wand-libtrace-rpm.repo
    #bintray-wand-libtrace-rpm - packages by wand from Bintray
    [bintray-wand-libtrace-rpm]
    name=bintray-wand-libtrace-rpm
    baseurl=https://dl.bintray.com/wand/libtrace-rpm/fedora/\$releasever/\$basearch/
    gpgkey=https://bintray.com/user/downloadSubjectPublicKey?username=wand
    gpgcheck=0
    repo_gpgcheck=1
    enabled=1
    EOF

    cat << EOF > /etc/yum.repos.d/bintray-wand-openli-rpm.repo
    #bintray-wand-openli-rpm - packages by wand from Bintray
    [bintray-wand-openli-rpm]
    name=bintray-wand-openli-rpm
    baseurl=https://dl.bintray.com/wand/OpenLI-rpm/fedora/\$releasever/\$basearch/
    gpgkey=https://bintray.com/user/downloadSubjectPublicKey?username=wand
    gpgcheck=0
    repo_gpgcheck=1
    enabled=1
    EOF