##Platform.mu Components
###Mu Runtime Environment
At the highest level, Mu can be operated from any runtime environment capable of supporting a CentOS or
RedHat Linux instance. The environment must have network connections to the target infrastructure
where applications and platforms will be deployed. In current practice this translates to a single Mu
master running in a default or dedicated VPC (Virtual Private Cloud) environment in Amazon AWS which
will be assumed for the remainder of this documentation.

###Mu Master(s) and Master VPCs
The Mu Master is constructed by means of the install/setup_master.sh script on a CentOS or RedHat
6.x instance. The master is able to deploy within the scope of the master’s AWS account. Mu design
allows for extending the scope of a master to multiple AWS accounts by cross-account role delegation,
or even outside AWS, but multiaccount use cases have not yet been tested.

An account can house multiple Mu masters; each master server manages its deployed targets and
targets are extensively tagged to indicate their managing master.  Security and configuration can include or exclude a master's ability to affect another master's deploys, depending on the use case.

Mu masters can be accessed by any method capable of issuing a Linux command on the server.
Deployers typically access and operate Mu masters by means of Jenkins servers, the Linux command
line, or integrations with arbitrary applications.

###Target VPC’s
Mu masters launch and manage deployments. The best practice and the typical pattern is to target
deployments to separate AWS VPC (virtual private clouds) to better control access and security. Mu has the
ability to launch complex deployments into more than one VPC and have the components communicate
across VPC boundaries by means of VPC peering.

###Target Artifacts
Mu provisions, configures and orchestrates a wide range of artifacts in target VPCs, including
instances, instance pools, load balancers, databases, DNS records, security groups, and virtually any
resource the target environment supports by API.

###Deployment Pattern
Figure 1 below shows a typical Mu deployment pattern
On the left a deployer accesses their eCAP master, in this case by means of a Jenkins interface
* The deployer issues an “cap-deploy …” command which references a deployment descriptor file.
Following the Mu “cat” metaphor a deployment descriptor is called a “Basket of Kittens” or
BOK for the related artifacts it deploys.
* The BOK, along with all referenced deployment artifacts are maintained in a deployment source
control repository, typically git. The Mu master manages the relationship with the git
repository through its utilities.
* The deploy command creates a target VPC, provisions all necessary artifacts including instances,
server pools, machine images, security groups, load balancers, etc.
* Artifacts “call home” to an Mu “Momma-Cat” service running on the master which configures and orchestrates each
artifact. The configuration and orchestration is called “grooming”.
* Grooming configures artifacts using Chef recipes specified in the BOK, orchestrates mutual
access and staging order using dependencies in the BOK, securely provides credentials to the
artifacts using vault references in the BOK and joins artifacts to a Nagios continuous monitoring
domain.
* Artifacts continue to communicate with “Momma Cat” for updates and notifications.

<center>
![Components](Components_images\/Components.png)

Figure 1 - Platform.mu Deployment Cycle 
</center>