## Overview
This tutorial will go through the steps necessary to set up the Orbit Lab and run this Orbit Mapper tool, viewing the active network connectivity in Gephi for visualization.

This tutorial should take 30-45 minutes to complete.

## Prerequisites
It's assumed that the experimenter has been granted access to the Orbit Lab and has completed the [Hello World tutorial](http://www.orbit-lab.org/wiki/Tutorials/a0Basic/Tutorial2) on Orbit Lab's wiki.

## Tools
* A Unix-like environment. Particularly, tools such as scp and ssh are needed.
* [Gephi](https://gephi.org/) to visualize the connectivity.

## Steps

1. Get a console on Orbit and prepare the nodes. 

    Power off all nodes, apply an image, and power on. For this tutorial, we'll use the topology of nodes 1-[1-4], 2-[1-4], 3-[1-4], 4-[1-4], denoted in OMF by [1..4,1..4]. This topology matches that in the [current example experiment definition](https://github.com/stevejarvis/orbit-mapper/blob/master/example/setup-exp.rb).

    ```
    ssh <username>@console.grid.orbit-lab.org
    omf tell -a offs -t [1..4,1..4]
    omf load -t [1..4,1..4] -i baseline.ndz
    omf tell -a on -t [1..4,1..4]
    ```

    _Note:  It may be that not all 400 nodes are operational. At the time of writing 11 of the expected 16 in this topology were available. The others may return "ERROR (NOT REGISTERED)". That is OK, there is no effect other than seeing only a subset of the designated nodes in results. The stdout of the above commands should specify which nodes are available, or you can request it at anytime with `omf stat -t [1..4,1..4]`._

    _Note 2: The nodes in your topology should be accessible over SSH now: `ssh root@node1-1`. Each of these nodes should have a wlan0 interface up (use `ifconfig`) with an assigned IP address. If not, try rebooting the node or reloading the baseline.ndz image._

2. Clone project to local computer and copy sources to the console.

    There is no Internet access from the Orbit Lab console, so the project must be sent over SSH from the experimenter's computer.

    ```    
    git clone https://github.com/stevejarvis/orbit-mapper.git
    scp -r orbit-mapper <username>@console.grid.orbit-lab.org:~
    ```

3. Install required gems on console.

    ```
    ssh <username>@console.grid.orbit-lab.org
    cd orbit-mapper/deps/
    gem install --user-install net-ssh-2.9.2.gem
    gem install --user-install net-scp-1.2.1.gem
    gem install --user-install builder-3.2.2.gem
    gem install --user-install sinatra-1.4.7.gem
    ```

4. Start example OMF experiment. 

    The experiment is not directly part of the mapping process, but necessary because it brings up the wireless (wlan0) devices and assigns them addresses. This is particular to the Orbit Lab; if the Mapper were run in an environment that had the desired interfaces already configured it would not be necessary. 

    The example experiment does only the minimal setup, and existing experiments hopefully need to incorporate few or zero changes. 

    _Note: If not using the default topology it is necessary to first edit setup-exp.rb to reflect the desired one, and if participating in a group experiment on ORBIT also specify unique IP addresses (easiest to just change the 3rd octet)._

    ```
    cd ../example
    omf exec setup-exp.rb
    ```

    Now wait a bit (depends on the number of nodes, for default topology probably less than 1 minute). Move on to the next step once "All interfaces are set up" is printed to stdout. Leave this process running, as the wireless interfaces will be taken down once it exits.

    _Note: Sometimes not all available nodes are successfully brought up, and in that case the experimenter should power cycle the nodes and try again (`omf tell -a offs -t [1..4,1..4]` and `omf tell -a on -t [1..4,1..4]`). By default, OMF will notify and fail to start the experiment if errors are encountered._

5. Start Orbit Mapper.

    In another shell, get a console on Orbit to run the mapping tool. 

    _Note: Again, if using a topology other than the default make changes in nodes.json to reflect this (and the changes should correspond to those made in setup-exp.rb in the previous step). If in a group experiment the "-p" argument can be used to operate the service on a non-conflicting port._

    ```
    ssh <username>@console.grid.orbit-lab.org
    cd orbit-mapper
    ruby bin/control.rb -m 10.10.0.10 -n lib/nodes.json -d 3 -o ~/connectivity
    ```

    These options specify:
    * -m 10.10.0.10: That the master IP -- or the controlling application -- has IP address 10.10.0.10. This is the address the control.rb application listens on, and in this case is the address of the dataplane interface of the Orbit console. You can retrieve the address of the host interface to the nodes with `ip addr`.
    * -n lib/nodes.json: nodes.json is the configuration file, containing the hostname, address, user, and SSH key to use for each node in the experiment. For a different environment or other network, this file should be used to specify the appropriate configuration.
    * -d 3: Sets a delay of 3 seconds between rounds of pings on each node and refreshes of the connectivity file result.
    * -o ~/connectivity: Specifies an output file of ~/connectivity.gexf, where the results will be placed. [GEXF format](https://gephi.org/gexf/format/schema.html) is the preferred format of a number of tools, including Gephi.

    One can see a complete list of the command line options and short descriptions with `ruby bin/control.rb -h`.

    Wait until the first series of "POST" requests to the control.rb application, which will be visible on stdout. The time it takes depends directly on the number of nodes involved, and for this topology should take just less than 1 minute. For this tutorial, it's assumed that the Mapper process stays running, but the initial mapping is completed at this point.

6. Copy the map file to local computer.

    In another shell on the local computer, copy the results from the Orbit host.

    ```
    scp <username>@console.grid.orbit-lab.org:~/connectivity.gexf ~/
    ```
 
7. View results in Gephi.

    Now, open the [Gephi](https://gephi.org/) application. If a welcome message opens, close it and choose File -> Open... and navigate to ~/connectivity.gexf. An import dialog will open, including information about the number of nodes and edges. Click OK.

    Assuming the network has full connectivity, the experimenter should see all nodes with directed edges to all other nodes. Gephi is quite fully featured and has some great visualization options. For a better intro, [see Gephi's quick start](https://gephi.org/users/quick-start/).

    ![gephi](https://raw.githubusercontent.com/stevejarvis/orbit-mapper/master/doc/gephi-demo.png)

    _Note: There may also be a warning about deprecated GEXF format. The file format is based on GEXF 1.2, which is actually current, so it's unclear why Gephi raises this warning. Anyway, it is harmless_.

8. Test taking a link down.

    Now let's sabotage a connection to change what was probably a fully-connected, relatively boring, graph. From the Orbit Lab console, get a console on node4-3 and use iptables to drop all traffic from node1-1.

    ```
    ssh <username>@console.grid.orbit-lab.org
    ssh root@node4-3
    iptables -A INPUT -s 192.168.0.1 -j DROP
    ```

    In the example experiment definition, IP addresses are assigned sequentially for nodes when wireless interfaces are brought up. So node1-1 gets address 192.168.0.1, node1-2 address 192.168.0.2, node4-4 address 192.168.0.16, etc.

    Wait about a minute for the connectivity information to update (a full round of POST requests to be sure, and again depends on the size of the subject network), then repeat steps 6 and 7. You can see the links between node1-1 and node4-3 are not longer present.

    _Note: This is actually the state depicted in the screenshot above._

## Cleanup
Stop the Mapper and the OMF experiment via `ctrl-c`. Each process will catch this signal and exit gracefully. The processes on each of the subject nodes notice when the controller is unreachable and will also exit cleanly after a few failed attempts to contact the controller.

## What's Next
Orbit Mapper can be queried via HTTP's GET request to provide current connectivity information from the perspective of any node involved in the mapping. This can be used to integrate the Orbit Mapper into new and existing experiments that require a particular topology. The connectivity information can also be manipulated dynamically during an experiment by use of [Orbit Lab's noise antenna](http://www.orbit-lab.org/wiki/Tutorials/c0WiFi/Tutorial2#UsingNoiseGeneratorinExperiments).

Also, see some potential [future work](https://github.com/stevejarvis/orbit-mapper/wiki/Future-Work) for desirable Orbit Mapper features and capabilities.