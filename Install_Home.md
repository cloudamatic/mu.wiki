## Installation Architecture and Terminology #
Cloudamatic is a server-based architecture – a master instance, called a “mu Server” creates and monitors a set of deployments.  Our metaphor features the mu Server as a mother cat – actually running a process called “momma-cat” – and the deployed artifacts such as servers, load balancers, firewalls, databases, etc. as “kittens”.  For that reason we refer to a deployment descriptor that controls a deployment as a “basket of kittens”.

## Installation Techniques #
There are currently two ways to create a Cloudamatic mu master -- a “from scratch” command line technique and  a simplified approach that uses AWS CloudFormation Console to bootstrap the more powerful Cloudamatic master. A Cloudamatic Mu master is currently an AWS CentOS Linux 6 instance running in your own AWS account.  Once bootstrapped and configured you’ll issue commands to the Mu master to create deployments, access deployment instances, and change and manage deployments.  

Over time we expect to add additional installation techniques, including but not limited to an AWS marketplace image you can simply launch to start a Cloudamatic master, and a managed service where you can provision an account and enter credentials to manage instances on your AWS accounts.

Regardless of the technique you select, you'll end up with a working master, a built-in "smoke test" verification script, and a series of built-in demonstration deployments to get you started learning Cloudamatic techniques.  You can then proceed directly with deployments, or consult the [Walkthru Sections](https://github.com/cloudamatic/mu/wiki/Walkthru) of this Wiki for a more stepwise approach to learning Cloudamatic Mu deployments.

## Assembling Essential Information #
You'll need to set up or identify several AWS artifacts to create a Cloudamatic Mu master.  This section leads you through the prerequisites and shows a sample "cheat sheet" that gathers the information together for an easy startup process.

### Roles and Permissions ###
You’ll need to give the Mu Master an appropriate AWS IAM (Identity and Access Management) role to issue AWS commands using the AWS API so that the Mu master can carry out its AWS provisioning tasks.   

We recommend you give the Mu master an administrator role “minus” any operations you want to specifically forbid, but you are free to take any approach you wish, understanding that the role must enable all the operations you want to carry out, such as launching and terminating instances, starting RDS databases, creating security groups and VPCs, etc.
  
### Key Additional Information	 ###
You’ll want to have in hand the following additional information to create the Mu Master:
- The AWS IAM role discussed above, preferably an administrator role.
- An Amazon AMI for the master.  You can use any CentOS 6 image, but we recommend one of the images listed in the Mu defaults.  We periodically refresh the list as we construct new images. 
- Your own IP address to allow yourself access to the Mu Master
- Your own Email to receive Cloudamatic management notificatoins
- The name of an AWS ssh key pair
- Two AWS availability zones that exist for your account.  AWS makes four AZs available for each account, but the specific zones vary by account.  Check your EC2 dashboard for your specifics.
- If you’re going to use the command line install approach, you’ll need an AWS virtual private cloud and public subnet to house the Mu master.  The graphical install creates the VPC and subnet for you.

We find the simplest approach is to organize the above information in a “cheat sheet” you can use to guide either a command based master build or a simplified CloudFormation based master build.   Create your sheet along the lines of the example below:

![InstallHome](Installation_Images/\cheat_sheet.png) 

For simplicity we suggest you do your initial experimentation in the US-East (N. Virginia) region.
Now you’re good to go!

## From Scratch Mu Master Build ##
It's easy to build a Mu Master from a CentOS 6 or RHEL6 AWS Linux image of your choice, or you can use one of the images we maintain in the [mu repository default images](https://github.com/cloudamatic/mu/blob/master/modules/mu/defaults/amazon_images.yaml ).

Follow [these instructions for the from-scratch build](https://github.com/cloudamatic/mu/wiki/scratch_install).  From scratch gives you the maximum amount of control, but requires a fair degree of interaction with both AWS and Linux.

## Cloudformation Mu Master Build ##
Cloudformation is an AWS DevOPS provisioning tool that delivers a subset of Cloudamatic capabilities.  Cloudformation’s chief strength is in AWS provisioning (creating resources) so it offers the simplest approach to creating a Cloudamatic Mu master without requiring the  AWS network provisioning or command line work involved in the "From Scratch" deploy.  

Follow [these instructions for the Cloudformation build](https://github.com/cloudamatic/mu/wiki/install_from_cloudformation).  The Cloudformation build takes a set of parameters and creates all the artifacts for you, delivering a Mu master at the end. 

## Verifying your Mu Master ##
Cloudamatic has a built in “smoke test” that you can run at any time to verify the correct operation of the Mu Master.  The smoke test runs each of three demonstration deploys, indicates success or failure, and tears down the deploys when done so you don’t incur ongoing costs.  Regardless of the build method, you can log into your Mu master a root using your supplied secure shell (SSH) credentials, then verify your correct installation by running the smoke test using the command:

	/opt/mu/lib/test/smoke_test.rb

You should see a result like the one below:

![InstallHome](Installation_Images/\smoke_test.png) 
 
Congratulations, you now have a working Cloudamatic Mu Master!  The next blog in this series will explore our demonstration deploys and how you can run and modify them to carry out your own deployments.


## Using your Mu Master ##
You can access your Mu master in a variety of ways, regardless of how you provisioned it.  You can:

- Log in via secure shell (ssh) as root and completely control the master using the ssh credentials you supplied in either type of provisioning
- Access the Mu master via its Jenkins interface and create Jenkins actions to drive Mu activities
- As root you can use the mu-create-user commands to create and manage nonroot users of the mu service, and 
- As a mu-created nonroot user you can carry out mu activities independent of other users on the Mu master

## Next Steps ##
Now that you have a working Mu master you might want to:
- View the [walkthrough section](https://github.com/cloudamatic/mu/wiki/Walkthru) on this Wiki to begin to understand deploy descriptors/Baskets of Kittens and other Cloudamatic key artifacts
- Take a look at the [demo deployments](https://github.com/cloudamatic/mu/tree/master/demo) that are part of Mu and begin to consider which ones most resemble your desired use cases
- Begin to modify the demos or start your own deployment descriptors
- Take a look at the [Jenkins interface](https://github.com/cloudamatic/mu/wiki/Jenkins_Home) to Mu 