## Command Line Mu Master Build  ##
Here’s a step-by-step guide to build a Cloudamatic master from scratch.  A number of actions reference the cheat sheet of AWS artifacts and parameters you created in the prior section.

### A note on VPC Creation ###
Using this technique you must create or reference an AWS virtual private cloud 

You have a wide range of options for your VPC, depending on your security needs and intended use. The simplest VPC is one with a public subnet for the Mu Master, but this configuration will not meet the requirements for all demos, specifically those that target the master VPC for demo deploys and require a private subnet.

As general guidance the CloudFormation technique can serve as a model for more complex VPC's, but you're free to create whatever is needed, up to and including placing the master itself in a private subnet fronted by a bastion host, a high security pattern.

### Step by Step Instructions ###

1.	Launch an EC2 instance:
  a.	Use the AMI from your cheat sheet
  b.	Reference the masterIAMrole you created and referenced in your sheet
  c.	Select an existing VPC and public subnet of your choice.
  d.	Specify a Public IP address unless you want to use an Elastic IP
  e.	Specify an existing SSH KeyName from your sheet
  f.	Specify a preexisting or new Security Group that opens the SSH port (22) to your AdminIPCIDR from your sheet

2.  If you’d prefer an Elastic IP, attach it to your new instance before proceeding.
3.  Use a terminal program of your choice to SSH to your new instance as root
![InstallHome](Installation_Images/\initial_login.png) 
4.  Access the Cloudamatic mu_setup script and copy it the master using a linux editor of your choice.
 ![InstallHome](Installation_Images/\edit.png) 
5.	Make the mu_setup script executable:

 ![InstallHome](Installation_Images/\chmod.png) 
6.	Execute the script:
  ![InstallHome](Installation_Images/\mu_setup_parms.png) 
7.	Fill out the parameters from your sheet:  
  a.	You can (and for security reasons should) skip the AWS_ACCESS and SECRET parameters as you’ve already given your master the more secure IAM Role approach  
  b.	Fill in Admin Email from your sheet  
  c.	Select an Admin password of your choice  
  d.	If you want to use the Jenkins graphical interface for Mu operations, enter a Jenkins password of your choice
  e.	Change the hostname if you’d like 

For simplicity, leave the other parameters alone for now.  Any of these parameters can be changed after install by rerunning the script.  
8.	Enter “O” to start the install.  The install takes about 35 minutes:
  ![InstallHome](Installation_Images/\start_mu_setup.png) 

And finally at the end …
 ![InstallHome](Installation_Images/\end_mu_setup.png) 

The [Install Home](https://github.com/cloudamatic/mu/wiki/Install Home) page illustrates how you can verify your master is correctly set up for deployment.

