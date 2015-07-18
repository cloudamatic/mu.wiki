## Mu Basic Usage
There are two paths to creating a Mu Master.  

- **Typical Installation**: The simplest and recommended path is to use our CloudFormation script to configure an appropriate Virtual Private Cloud and master with all features enabled, including both a command line and Jenkins GUI user interface.
- **Custom Installation:** If you prefer, you can also create your own VPC and manually provision a Mu Master.  This gives you more control over the shape of the master VPC and individual settings

## Typical Installation -- CloudFormation bootstrap script
In this approach we use AWS Cloudformation to bootstrap a Cloudamatic mu master, which you can then use for the Cloudamatic extended capabilities.

1. Create two required AWS account artifacts:
    - Create a file in S3 containing the private key you want mu to use to access GitHub.  Cloudamatic may be public, but your ancillary repositories may not be.
    - Create or note an AWS role with permissions you want your mu master to have on your AWS account.  You'll need permissions for provisioning instances, adjusting tags, creating EBS volumes, perhaps RDS databases, etc.
2. Download the [Cloudamatic CloudFormation template](https://github.com/cloudamatic/mu/blob/headless/install/cfn_create_mu_master.json) for master creation.
2. Launch the template from AWS command line or console 
3. You'll need to fill in required parameters for:
    -  **adminEmail**: The e-mail address of the administrative user for the server, for notifications
    - **JenkinsAdminEmail**: The e-mail address for the administrative Jenkins user. Sadly Chef requires this be different than admin email 
    -  **AdminIPCIDR**: The IP address you will initially use to connect to the master for admin access, in CIDR format, e.g.. 50.1.1.1/32 
    -  **adminPassword**: Password used for mu and Jenkins admin users.  Both are parallel admin functions using different interfaces
    -  **KeyName**: Name of an existing EC2 KeyPair to enable SSH access to Cloudamatic Server
    -  **GitHubKey**: The S3 address of a private key to access GitHub for your repositories.
    -  **masterIAMRole**: The IAM Role you created that defines what your Master can do on AWS
    
    The other parameters to the template are filled with reasonable defaults -- change them if needed.

4. Execute the template, changing defaults and filling in parameters as needed.  It takes about a half hour to set up a Mu master.  
5. Access the master via the Cloudformation output parameters.
    - Use the address from sshURL output parameter to SSH to the instance, using the private key of the keypair you referenced in KeyName.  Tail the /root/setup.out file to view progress.
    - Once setup is complete, use the address from the JenkinsURL out parameter to access the Jenkins interface.  Log in as the default administrator "mu_user" with the password you supplied in adminPassword

## Custom Installation
The Cloudformation installation works by populating environment variables then firing the mu_setup script.  mu_setup has a manual mode where you can supply all parameters by hand.  Using this technique you must create a virtual private cloud and Master instance yourself.

### Creating a Virtual Private Cloud
You have a wide range of options for your VPC, depending on your security needs and intended use.  The simplest VPC is one with a public subnet for the Mu Master, but this configuration will not meet the requirements for all demos, specifically those that target the master VPC for demo deploys and require a private subnet.

As general guidance the CloudFormation stack can serve as a model for more complex VPC's, but you're free to create whatever is needed, up to and including placing the master itself in a private subnet fronted by a bastion host, a high security pattern.

### Setting up the Master
1. Launch an AMI in the public subnet of a VPC for simplest deploy.  More secure and advanced deploys can be done in the private subnet of a VPC with a bastion.  We recommend our hardened public CentOS 6 AMI which you can find in the repository in *mu/modules/mu/defaults/amazon_images.yaml* as the CentOS 6 AMI.
2. ssh to your instance using the key you launched with
3. As a one-time operation put the installer in /root, from the install directory of our repository.  You can install wget and pull it there, or just paste it in an editor.
4. Make the installer executable and run it
5. Fill in the required environmental variables in the display, along the lines of:

![Usage](Usage_images/\Usage.png)

### Using the Master
You can access the master via the root account or a privileged or unprivileged user account.  The overall paradigm is:

* Develop your deployments in a user account
* Use a privileged user account or the root account for production deploys

Since each account has its own namespace in Mu and Chef this will allow you to have more than one person working on common components without stepping on each other.  Manage your merges via Git.

For simplicity we'll describe usage from the point of view of the root account.  The main difference in user accounts is that the path for platform deployment repositories is local to the user at ~/.mu/var instead of in /opt/mu/var for root.  And, of course, the unprivileged user cannot access common components, which are reserved for the enterprise and production.

### Directory Structure
Working from the point of view of root, mu shared artifacts live in the /opt/mu directory unless you've selected different MU_INSTALLDIR. You'll see:

![Usage1](Usage_images/\Usage1.png)

bin: holds the mu tooling binaries, rebuilt every time you update mu
etc: holds environmental information -- most importantly the mu.rc file with ENV variables
lib: holds the actual mu tooling that supports and updates the binaries
var: is the MU_DATADIR (unless you changed it in setup) and holds the repositories for your platform deploys

### Repositories
Mu comes configured to use github for its repositories, but any git repository will suffice.  Mu itself is cloned into $MU_INSTALLDIR/lib.

In addition, you'll create a "platform repository" in git for each deploy or group of deploys you want to manage.  A single platform repository can hold multiple deployments, but be aware that the entire repository is uploaded to Chef memory as a whole.  Partition your projects accordingly so you don't step on yourself.

You can have as many project repositories as you need.  Add more repositories after the initial install by running mu-configure (below) 

### Main Commands
Use the mu tooling's commands to do your actual work. Each command has an -h option for help

Command  | Purpose
------------- | -------------
mu-cleanup  | Clean up a deploy with its dozens of artifacts in aws and on server
mu-deploy  | Deploys a stack, including dry run and keep alive on fail
mu-node-manage | Carry out individual and bulk management operations on nodes
mu-momma-cat | Fires up the management process
mu-self-update | Updates the binaries from latest code
mu-upload-chef-artifacts | Uploads current cookbooks
mu-user-manage | Uploads current cookbooks

Lesser known commands, used mainly in setup:

Command  | Purpose
------------- | -------------
mu-firewall-allow-clients | Opens master firewall to nodes
mu-gen-docs| Generates the online documentation
mu-load-murc.rb | Loads up the rc file in /opt/mu/etc or elsewhere in user account.  Used in setup
mu-aws-setup | Manage relationship between master and AWS account re EIPs, SG, log buckets, etc

### Cycle of Life
This is a typical development cycle for deploys using mu tooling:


1. Create your repository in /opt/mu/var if not already there with a git clone
1.	Build or test your BOK with a mu-deploy –d
1.	Carry out your deploy with a mu-deploy
1.	List nodes with knife node list, or look at /opt/mu/var/deployments or local equivalent
1.	ssh as needed with node name, see what's up on the node.  
1.	Destroy your deploy with a mu-cleanup

### Operations Overview

#### Managing Chef resources in your Chef master instance

**mu-upload-chef-artifacts** handles the synchronization of your local and foreign Chef recipe repositories into your Cloudamatic master.  We use Berkshelf for coordination with remote cookbooks.

    # mu-upload-chef-artifacts -h
    Syncs Chef code to running Chef master. Optionally refreshes from git.
    Usage: /opt/mu/lib/bin/mu-upload-chef-artifacts [-a|-r repo_name[:branch] [-r repo_name[:branch] [...]]] [-f [-c <commit>] ] [-d] [-n] [-s]
        -f: Forcibly re-sync Chef repos from Git before uploading
            to Chef. Saves your working changes unless -d is specified.
        -c <commit> (requires -f and at most one -r): Reset to a specific commit.
        -d: Discard any uncommited changes to currently checked-out branches.
        -n: No purging of Chef resources, just uploads new Chef data without
            expunging old resources from the running server.
        -s: Shortcut mode. Update cookbooks only. Implies -n.
        -a: Upload currently checked-out branch from ALL Chef repos. Cannot be used
            with -c or -r.
        -b <branchname>: Upload the named branch from ALL Chef repos. Useful if
            you want to use, for example, only master from every repo.
        -r: A Chef artifact repository to upload. Can specify multiple. See list
            below. Optionally, specify a branch by appending :branchname (this will
            override -b).
    
    Known Chef artifact repositories, as set by mu-configure. Ordered
    from lowest priority to highest:
    mu
    myorg_platform

Example uses:

_Upload Chef code from currently checked-out branches of all known repositories, but skip purging existing Chef artifacts from the running server:_

    mu-upload-chef-artifacts -n

_Upload Chef code from whatever Mu branch is currently checked out, and from the **newfeature** branch of the **myrepo** repository:_

    mu-upload-chef-artifacts -r mu -r myrepo:newfeature

_Upload Chef code from all known repositories, forcing them to use the **master** branch:_

    mu-upload-chef-artifacts -b master

_Upload Chef code from all known repositories, forcing them to use the **master** branch, resetting to the last commit and discarding all unstaged changes:_

    mu-upload-chef-artifacts -f -d -b master

#### Updating the Mu tools or using alternate versions

**mu-self-update** manages your local copy of the Mu deployment tools and
baseline Chef recipes.  Its main use is to switch between Git branches to
work with experimental features.

    # mu-self-update -h
    Updates Mu scripts in /opt/mu/lib/bin. Optionally refreshes from git.
    Usage: /opt/mu/lib/bin/mu-self-update [-b <branch>] [-f [-c <commit>] ] [-d]
        -f: Forcibly re-sync /opt/mu/lib from Git.  Saves your
            working changes unless -d is specified.
        -c <commit> (requires -f): Reset to a specific commit.
        -b <branch>: Use a branch in /opt/mu/lib other than master.
        -d: Discard local changes to current branch.


#### Managing your Mu and Master configurations.

**mu-configure** can be used to reconfigure the parameters of your Cloudamatic master. It works identically to **mu_setup**. Your configuration is stored in _~/.murc_ by default.

#### Deploying an application stack

**mu-deploy** creates a deployed application stack from a .json
description file.  See the _applications/_ directory of your Mu repository for
examples.

#### Removing an application stack

**mu-cleanup** removes an application stack created by **mu-deploy**


### Mu Debugging techniques
Things rarely go as planned the first time.  Here are some tips:

* For BOK’s use the –d for dryrun
*	Can use either JSON or YAML
*	For nodes that will not bootstrap, get the key from .ssh/deploy*, ssh to bastion, ssh to instance, run chef-client
*	Grooming problems – ssh to node, and rerun userdata, trace mu-momma-cat.log on master.  Userdata is in /var/lib/cloud/instance/user-data.txt

### Chef debugging techniques
Often you want to iterate on the configuration phase until it's just right.

#### Remote in mu Repository
This technique makes use of the mu tooling to repeat the configuration portion of a deploy
* Find recipe in mu repository (/opt/mu/var/MYREPO…) and modify
* mu-upload-chef-artifacts –r MYREPO [-n –s] (note that the switches will speed things by only uploading changed cookbooks, but if you've changed a role or something noncookbook you will miss the change with the switches)
* ssh to node and rerun chef-client.  You can narrow things down to the one cookbook with the -o switch

#### Remote with cache:

This technique bypasses mu's upload process for a faster but very unofficial turnaround
* Find recipe in local cache and modify it.  For root the local cache is in /root/.chef
* Upload the modified cookbook with knife cookbook upload
* ssh to node and rerun chef-client, maybe with -o


#### chef-local
This technique is a way to work directly on a node without going back and forth to the master.  It can be very productive when you're doing iterative cookbook development, especially from scratch

Here's what we do:

* Get node attributes from the master with knife node edit or knife node show - something like `knife node show -f json "NODENAMEFROMDEPLOY"`
* Get node environment from master with knife environment with `knife environment show [your env name] -f json`
* ssh to node
* Copy the cookbook cache that master put on the node to ~/cookbooks.  Depending on your node OS the commmand will look something like `cp -R /var/chef/cache/cookbooks/ /root`
* Create skeleton local nodes/attributes by running chef-client -z
* Edit the local node skeleton in ~/nodes by replacing its contents with node attributes from master
* Create ~/environments and put the environment from the master there
* Run locally with chef-client –local-mode –l info –o cookbookname

Here's an example of a command:

`chef-client --local-mode -l info -E mytestenv -o somecookbook::somerecipe`

The cookbook will be run from the local copy in ~/cookbooks.  No need to upload or anything like that.  Edit, rerun, etc.
