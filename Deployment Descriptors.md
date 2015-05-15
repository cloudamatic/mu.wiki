## Introducing the "Basket of Kittens"
The key paradigm for Cloudamatic and its mu tooling is:

* Fully describe all elements of a deployment, regardless of complexity, then
* Interpret and create the deployment based on the description

A *“basket of kittens”* or BOK is a mu deployment descriptor that declares:

-  All components of a deployment, e.g. servers, firewalls, load balancers, virtual networks, etc.
-  All interrelationships and dependencies among and between the components, and 
-  Encrypted credential locations (but not the credentials themselves!)

Initially BOK's were expressed in JSON enhanced with ERUBIS templating. Now an additional easier-to-read YAML/ERUBIS format is available, again with ERUBIS templating.  The ERUBIS capabilities of a BOK allow for modular development and invocation.  All but the simplest
BOKs tend to involve a master BOK and includes of a number of child BOKs, typically one per class of component, e.g. server, load balancer, etc.

###BOK Classes and Getting Help
BOK Classes represent building blocks of a deployment, and typically correspond to infrastructure artifacts that will be provisioned and orchestrated, such as deployed servers, server pools, firewall rules, etc. 

A [[full list of classes | Technical Documentation]] is available from any Cloudamatic master at an address of the form:

 http://**master-address**/docs/frames.html

The BOK classes are documented under MU::Config::BasketofKittens, as shown in Figure 1 below.  Note the current top level classes you can configure in a BOK, which are (using AWS as a target):



- admins: Administrators of the deployment, for notifications, etc.
- cloudformation_stacks: mapped to AWS CloudFormation Templates
- databases: mapped to AWS RDS databases
- dnszones: DNS Zones
- firewallrules: Firewall configurations, mapped to AWS Security Groups
- loadbalancers
- server_pools: mapped to AWS Autoscale Groups and related artifacts
- servers: mapped to AWS instances
- vpcs: mapped to AWS VPCs 

<center>
![DeploymentDescriptors](Deployment_Descriptors_images/\api.png)

Figure 1 -- Example of documentation for Basket of Kittens
</center>