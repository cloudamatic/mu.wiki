##High Level Architecture #
###Introducing the mu Tooling
As noted in our home page, the deployer and developer tooling and libraries for the Cloudamatic deployment platform are referred to as "mu".  If you're interested, the "mu" name refers to the physics concept of coefficient of friction, which Cloudamatic works to reduce, and to our ongoing "cat metaphor".  It's also much easier to type than "Cloudamatic"

For brevity all references in this documentation will relate to "mu" or "Mu".
###mu Interface
A wide range of options are available for interacting with mu, ranging from standard development
capabilities such as a Jenkins continuous build server to the linux command line or any portal or
capability able to interact with a Linux instance or command line. This wiki focuses on the linux
command line interface as it offers the richest set of capabilities to the deployer and developer roles.

###mu Services and Utilities
Utilities provide the entry point to the range of mu services. Utilities are available for deployment,
cleanup, self-update to mu itself, service management, cookbook management and
many other capabilities.

The utilities provide access to the mu services which provide the orchestration, provisioning,
monitoring and management capabilities of the platform.

Both the utilities and the services they interact with operate by calling the mu libraries, which are
implemented in the Ruby language. Any program or interface with proper authorization and access to
the mu libraries are able to access the full range of mu capabilities.

The mu libraries roughly address four key areas of capability:
* Provisioning creates resources for a deployment on a target infrastructure such as a cloud
infrastructure-as-a-service or virtualization engine
* Configuration brings the resources into the desired state, in terms of both platform (libraries,
databases, application servers, etc) layers and application layers.
* Management connects the resources to the eCAP server, monitors their status and adjusts them
as needed over their lifecycle
* Orchestration connects the resources to each other as an overall deployment, managing
concerns of access, peering, etc.

###Abstracted Services #
The provisioning and configuration services are abstracted services, built on top of an API layer that
allows provisioning to address programming interfaces for multiple clouds through a single abstraction.
The provisioning layer implements our current deep and broad integration with the AWS API but
any arbitrary cloud or other API can be integrated.

Likewise the configuration service operates through an abstraction layer that currently addresses the
Chef configuration mechanism but can be extended to Puppet, Ansible, Salt, etc

###Concrete Services#
The Management and Orchestration services are concrete services implemented directly by mu.
Management interacts directly with a Nagios service that is extended to every deployed node for overall
continuous monitoring. Orchestration is a core capability of mu and is carried out directly through
mu services. The “Momma-Cat” process, for example, interacts directly with nodes and other artifacts
throughout their lifecycle, including initial configuration and “regrooming” or reconfiguration as a result
of external events such as a scaling event

