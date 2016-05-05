Welcome to the Breakout 1 Umbrella: DASPOS Workshop Container Strategies for Data & Software Preservation repository

More information about Umbrella is available at the [Notre Dame Cooperative Computing Lab's Umbrella page](http://ccl.cse.nd.edu/software/umbrella)

This github repository contains info, links, files for participating in the Umbrella Breakout sessions at the DASPOS Workshop [Container Strategies for Data & Software Preservation that Promote Open Science](https://daspos.crc.nd.edu/index.php/workshops/container-strategies-for-data-software-preservation-that-promote-open-science) held at Notre Dame University 5/19-20/2016 . 

The breakout sessions are related to the 5/19/2016 Umbrella workshop talk [Combining Containers and Workflow Systems for Reproducible Execution](https://daspos.crc.nd.edu/index.php/14-daspos/workshops/55-workshop-7speak#dthain)presented by Douglas Thain, Professor of Computer Science and Engineering, University of Notre Dame, DASPOS Co-PI and the subsequent [talk and demonstration](https://daspos.crc.nd.edu/index.php/14-daspos/workshops/55-workshop-7speak#avyu)presented by Alex Vyushkov, Assistant Manager, Research Programmer, Center for Research Computing, University of Notre Dame. 



<h2>Technology Preview:Umbrella</h2>

<a href=Umbrella.png><img align=right HEIGHT="300" src="http://ccl.cse.nd.edu/software/umbrella/Umbrella.png"></a>
<p>
Umbrella is a tool for specifying and materializing
comprehensive execution environments, from the hardware all the way up to
software and data.  A user simply invokes Umbrella with the desired task, and
Umbrella parses the specification,
determines the minimum mechanism necessary to run the task,
downloads missing dependencies, and executes the application through the available minimal
mechanism, which may be direct execution, a system container (<a href=http://ccl.cse.nd.edu/software/parrot/>Parrot</a>, <a href="https://www.docker.com/">Docker</a>, <a href="http://en.wikipedia.org/wiki/Chroot">chroot</a>), a local
virtual machine (i.e., <a href="http://www.vmware.com/">VMware</a>), or submission to a cloud environment (i.e.,
<a href="http://aws.amazon.com/ec2/">Amazon EC2</a>) or grid environment (i.e., <a href="http://research.cs.wisc.edu/htcondor/">HTCondor</a>). 
</p>
<p>
Umbrella involves multiple sandboxing and virtualization techniques, however, the key idea of Umbrella is 
to construct a sandbox for an application during runtime by <b>mounting</b> all the os, software, and data dependencies into a virtual root filesystem without copying them. The usage of mounting mechanism allows multiple sandboxes 
share the same dependencies concurrently.
</p>
<p>Please use the following citation for Umbrella in a scientific publication: </p>

Haiyan Meng and Douglas Thain, _Umbrella: A Portable Environment Creator for Reproducible Computing on Clusters, Clouds, and Grids_, Workshop on Virtualization Technologies in Distributed Computing (VTDC) at HPDC, June, 2015. DOI: 10.1145/2755979.2755982

<p>
<h2>More Info</h2>
<dir>
<li> <a href=http://ccl.cse.nd.edu/software/umbrella/download.shtml>Download Umbrella</a>
<li> <a href=http://ccl.cse.nd.edu/software/umbrella/manuals/umbrella.html>Umbrella User's Manual</a>
<li> <a href=http://ccl.cse.nd.edu/software/umbrella/help.shtml>Mailing List</a>
</dir>