This page covers instructions that will help with installing OpenLI via the RPMs that we have created for Centos / RHEL / Fedora.

## Package Installation

### Centos / RHEL

NOTE: only Centos 7 and Centos 8 are currently supported by OpenLI.

Run the following commands:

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

For Centos 7, you'll also need to run the following:

    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm


For Centos 8, do the following instead:

    sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm

Centos 8.1 has an issue where the libzstd packages are not available in any of the official repositories. To resolve this, you will also need to run:

    sudo yum install -y wget pkgconf-pkg-config
    wget -N https://archives.fedoraproject.org/pub/archive/epel/8.1/Everything/x86_64/Packages/l/libzstd-1.4.4-1.el8.x86_64.rpm && sudo rpm -i libzstd-1.4.4-1.el8.x86_64.rpm
   
Now you should be able to install the packages for any of the OpenLI components using:

    sudo yum install openli-<component>

where component is one of `mediator`, `provisioner` or `collector`.

Now refer to the [[Configuration and Running OpenLI page|Configuring-and-Running-OpenLI]] for instructions on how to get your new OpenLI install up and running.

### Fedora

Run the following commands:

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

Now you should be able to install the packages for any of the OpenLI components using:

    sudo dnf install -y libtrace-devel
    sudo dnf install openli-<component>

where component is one of `mediator`, `provisioner` or `collector`.

Now refer to the [[Configuration and Running OpenLI page|Configuring-and-Running-OpenLI]] for instructions on how to get your new OpenLI install up and running.