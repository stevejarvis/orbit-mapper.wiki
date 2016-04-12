Here's how to use the tool and see how it works.

1. `scp -r` the project to Orbit
2. Install gems from deps/
3. ssh to Orbit Lab and `omf tell -a offs -t all`
4. `omf load -t [1..4,1..4] -i baseline.ndz` (or whatever the desired topology is)
5. `omf tell -a on -t [1..4,1..4]` (assuming the topology is as defined in the current experiment example)
6. `cd orbit-mapper/example; omf exec setup-exp.rb` (sometimes requires another reboot of nodes to succeed)
7. (in another shell on Orbit, once "All interfaces are set up" prints. wait a bit.) `cd orbit-mapper; ruby bin/control.rb -m 10.10.0.10 -n lib/nodes.json -d 3 -o ~/mapdef`
8. `scp orbit:~/mapdef.gexf ~/` and open that file in Gephi
9. (in another shell on orbit) `ssh root@node1-1 "iptables -A INPUT -s 192.168.0.11 -j DROP"` (IPs are assigned sequentially, and in the current state of Orbit and this topology, node 4-3 gets address 192.168.0.11)
11. `scp orbit:~/mapdef.gexf ~/mapdef2.gexf` (open it in Gephi too, notice the link between _node1-1_ and _node4-3_ is no longer present)

### Color in Gephi
Color the links in Gephi based on the RTT (for example). 
 * Click Edges -> Attributes -> RTT -> Choose a colorful palette -> Apply

![gephi](https://raw.githubusercontent.com/stevejarvis/orbit-mapper/master/doc/gephi-demo.png)

 * Show the node labels by clicking the **T** at the bottom.