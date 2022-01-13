## OpenLI Tutorial 06: The OpenLI Training Lab

[![OpenLI Tutorial 06](https://wand.nz/~salcock/openlithumbs/006.png)](https://www.youtube.com/watch?v=xsra80r1n6c)

You may either watch the tutorial lesson on YouTube by clicking on the image above, or you can [download the slides](https://wand.nz/~salcock/openlitutorial/006%20-%20OpenLI%20Training%20Lab.pdf) and read them alongside the transcript provided below.

***

Welcome back -- we are now about to begin the sixth lesson in the OpenLI training series. In this chapter, I’m going to introduce you to our virtual OpenLI training lab and show you how to get it set up and running on your own machine.

Once you’ve completed this lesson, you’ll be ready and able to participate in some hands-on exercises that are coming up in future chapters of this training series.

***

So before I get into the specifics, let’s quickly go over the design of this training lab and what you will be able to use it for.

In essence, the lab that we’ve created is a sandbox environment that you can use to experiment with an OpenLI deployment, without having to worry about buying hardware or putting devices into your network. We instead provide docker containers that run each OpenLI component, as well as a container that will act as a fake LEA to sink and display your experimental intercepts.

The containers are fairly lightweight and the example intercepts are small and low bandwidth so you don’t need special dedicated hardware to run the lab. All of the lab containers should be able to run side-by-side on a single Linux server, laptop or even a VM. Most importantly, you won’t need to tap a network to provide interceptable traffic to the lab -- we instead provide pcap traces that can be replayed into the lab network to emulate real-world traffic that can be intercepted.

***

Most importantly, the lab will enable you to get some hands-on experience configuring and running the various OpenLI components in a controlled and already-tested environment. You’ll be able to see the results of your efforts and get used to the techniques that we recommend for validating and debugging OpenLI deployments. You’ll also be able to experiment with the REST API for provisioning intercepts and adding LEAs, so you will become familiar with the API before having to integrate it into your own existing management systems.

***

Because the network traffic seen by the lab capture interface is derived from pcap traces, you will be able to conduct controlled experiments. You can replay specific traffic patterns on demand and confirm that the intercepted records correspond to the packets that you would expect to have been intercepted for that particular traffic flow. You will also be able to upload your own pcap traces into the training lab and see how OpenLI copes with traffic from your own network.

***

Finally, we have tried to design our hands-on exercises to gradually introduce more complexity over time. So once you learn the basics, then we will then show you how to improve an OpenLI deployment to be more robust and secure by adding encryption, authentication and message brokering capabilities. By the end of our tutorial, you should be well prepared to undertake a deployment of your own on a real network, with proper security in place.

***

The technology that enables us to create such a training environment for you is Docker. Hopefully, most of you have at least some passing familiarity with Docker and containerization by now, but Docker can be quickly summarised as a system for running applications within their own isolated virtual user space environment (called a container) on top of an existing host machine.

The containers share the operating system of the underlying host, but otherwise each container will have their own process space, user libraries and home file system which cannot be accessed by any other container. Compared with traditional virtual machines, containers have low resource requirements and you can easily run multiple containers at the same time on commodity hardware or even a laptop.

Container images can be easily shared and users can easily extend existing images to add additional software components. There is an entire eco-system dedicated to publishing container images, called docker hub, and there are base container images available there for just about every Linux distribution you can imagine. Docker itself is open-source and freely available for anyone to use, so it is an excellent fit for our OpenLI training lab.

***

So the first step in setting up our lab is to install docker itself. The Docker team have provided excellent documentation that you can easily follow to achieve this. The first link on the slide (https://docs.docker.com/engine/install/) will give you instructions for installing Docker for your particular Linux distribution. The second link (https://docs.docker.com/engine/install/linux-postinstall/) will show you how to configure docker so that it can be run as a non-root user, which I recommend you do if possible -- the rest of the instructions on that page can probably be ignored for now.

Because Docker relies on the host operating system to run the containers, you will still need a Linux machine to act as the host for your OpenLI docker containers. This is the trade-off that allows containers to be much more lightweight than a full virtual machine -- you cannot run Linux containers on a Windows Docker install, or vice versa.

***

Once you have docker installed, your next step will be to download our lab setup script from the OpenLI training lab github repository. You may need to install git using your preferred package manager first, but otherwise this can be done using a single git clone command (as shown on the slide).

***

Inside the directory that was just downloaded by the git clone command, there will be a shell script called setup.sh. This script will do all of the work of building and starting the training lab containers for you, but as always with scripts that you download from the Internet, make sure you take the time to read over the script before running it to make sure that you understand what it is going to do to your system.

Once you’re satisfied that the script is OK, simply execute the script within the openli-training-lab directory and wait for it to finish.

***

Once that has completed, there will be four docker containers running on your host machine. One for each of the OpenLI components: provisioner, collector and mediator, as well as a fourth container which is acting as a pretend LEA that will receive and decode your experimental intercepts. 

Each container will already have the relevant OpenLI packages installed, so you do not need to follow any of the steps from our previous lesson for any of these containers.

***

The setup script has also created virtual networks that link the containers together using the topology depicted here on this slide.

Each container is connected to an upstream network which allows them to connect out to the Internet -- this network can be used for installing software packages or any other situation where you need to download something from an external server. All inbound connections will be firewalled by the docker host and therefore never be seen by the containers.

The three OpenLI component containers are also connected to each other via a second network, called the OpenLI lab network. This is the network that will be used by the provisioner to issue instructions to the other components, and will be used by the collector to forward intercepted packets to the mediator.

Finally, there is a third network called the OpenLI packet capture network. This is the network that is being tapped by the OpenLI collector and any packets that appear on this network may be subject to interception by our lab system.

***

In terms of interface naming, I’ve tried to keep things consistent and simple to understand across all of the containers. The eth0 interfaces provide access to the upstream Internet via the docker host. The eth1 interfaces on each container are used for OpenLI-specific communication between components. The mediator has an eth2 interface, which is a direct connection to eth1 on the LEA container. This link is used by the handovers to pass the output of OpenLI to our fake LEA. The collector also has an eth2 interface, and this is the interface that will be intercepting traffic on the packet capture network.

***

To access the running containers, you can use the docker exec command to run a bash shell on the desired container.

You will need to know the name of the container you want to run a shell on; fortunately, we’ve used a fairly obvious naming scheme for the containers so it shouldn’t be too difficult for you to figure out the names for each container.

An example command is given at the bottom of this slide, which will start a shell on the LEA container. Simply swap out `openli-agency` for another container name to log in to a different container instead.

Once you’re logged in you will see a terminal prompt: root @ some random set of hex characters. Don’t stress too much about being root on your containers; docker will prevent you from modifying anything that is borrowed from the underlying host’s operating system.

***

If you do manage to mess up a container, or just want to halt a particular container for some reason then you can do so using the `docker stop` command followed by the container name. Do note that any local modifications to the container, including files that you may have created on the local file system (such as OpenLI config files), will be lost once the container is stopped -- make sure you have backup copies of anything that you might want to reuse.

Once a container has been stopped, you can restart it by running the docker run and docker network connect commands for that container that can be found in the latter half of the setup.sh script that you previously ran to initialize the lab environment.

If you want to reset all of your containers back to their original state, then simply run the setup.sh script from the OpenLI training lab git repository again. This will return you to a clean slate for all containers, but once again any local modifications to any container will be lost.

***
So now you should have a working instance of the OpenLI training lab, and be able to log in to any of the individual containers in that lab environment. Next time, we will take a closer look at the provisioner container and walk you through how to write a suitable config file to get the OpenLI provisioner up and running.

Until next time, thanks for tuning in.



