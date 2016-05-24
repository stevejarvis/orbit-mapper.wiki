There are a number of areas for good future work and extensions to the current application.

## Topology Finding
One of the most meaningful (and more difficult) extensions would be the ability to make a query to the console, describing a desired topology, and get in response the list of nodes that provides such a topology. Finding the list of nodes to provide a given topology seems to be a hard problem.

## Integrate with OMF
Ideally, this functionality would be available in OMF natively, and mapping determined alongside noise antenna manipulation and the like. Also hard, but in the software engineering sense more than algorithmic. 

## Ability to Control Mapper from Experiment
Right now the work flow is to start an experiment (sets up wireless interfaces), then start the mapper to determine connectivity and visualize, then the experiment queries the controller for visibility from particular nodes, and once a topology is found (probably by manipulating noise antennas) the experimenter can kill the mapper, at which time the experiment continues running with the discovered topology. It'd be nice to instead support receiving a signal on the client to stop the application (send directly from the experiment, maybe).

## Share or Automate Configuration
There must be a defined set of nodes for both the OMF experiment definition and the mapper, and right now they're managed separately. It'd be more desirable to design them to share a defined topology.

## Live Update Visualization
The only UI available in the Orbit lab is the console, or the OML results web page on port 5054. Because of this, the work flow is to export (via scp) the GEXF file off the console and view on another host. It'd be more desirable to view it on the controller. This could be quite easily accomplished if another port was opened to the console for HTTP traffic. Could use a js library like [sigmajs](http://sigmajs.org/).

## New Export Formats
The mapping tool currently exports to GEXF, the format defined by Gephi and used by a handful of current tools. However, not all tools are compatible (like [Otter](https://www.caida.org/tools/visualization/otter/)), and it'd be relatively simple to add a switch and logic to export the connectivity info to other formats.