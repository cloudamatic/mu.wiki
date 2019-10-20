Ideal for long-term resource management and Chef-based ecosystems.

### Quickstart
* Run the [install shell script](https://raw.githubusercontent.com/cloudamatic/mu/master/install/installer) as root on the target host
* When prompted, enter required configuration values for `Public Address`, `Admin Email`, and `Local Hostname`.  These can also be passed to the installer with `--public-address`, `--mu-admin-email`, and `--hostname` options. Other configuration values may be specified now, or changed post-installation by running `mu-configure`.
* Log out and back in, or source the root user's `.bashrc` file, to update paths and other environment variables
* Create non-root developer or administrator accounts with `mu-user-manage` or, for non-production test environments, simply start using Mu

### Bundled Features
* Pre-built Ruby and Python environments for cloud utilities
* Chef Server
* Automatic Nagios monitoring of Mu-managed nodes
* 389ds LDAP directory
* Centralized rsyslog repository

### Supported platforms
* CentOS 7/RHEL 7 (recommended)
* Amazon Linux 2
* CentOS 6/RHEL 6

### Requirements
The installer expects to be able to reach external Git and Yum repositories, and must be run on a host with internet connectivity.

As part of the installation, you will be prompted to enter or confirm a `Public Address`. This should be the DNS name or IP address by which Chef client nodes should reach your Mu Master's Chef server. Typically this is the machine's IP address, but forwarded public IP addresses, proxy servers, and non-obvious DNS names can all be valid.

A typical Mu Master will manage deployments for one cloud provider, and so is usually deployed on an instance in that cloud provider with sufficient privileges to create and manage other cloud resources via an admin [IAM Profile](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html) or [Service Account](https://cloud.google.com/iam/docs/service-accounts). You can also choose to assign privileges more carefully, explicitly supplying cloud credentials via `mu-configure` to accounts with the exact scopes and privileges needed for your project.