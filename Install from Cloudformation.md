## Cloudformation Mu Master Build ##
Cloudformation is an AWS DevOPS provisioning tool that delivers a subset of Cloudamatic capabilities.  Cloudformation’s chief strength is in AWS provisioning (creating resources) so it offers the simplest approach to creating a Cloudamatic Mu master without requiring command line 

Here’s a step-by-step guide to launch your first Cloudamatic Mu master using the Cloudformation/AWS Console technique:

1.	Copy Cloudamatic’s [cfn_create_mu_master.json](https://github.com/cloudamatic/mu/blob/master/install/cfn_create_mu_master.json) template to your local workstation

2.	Initiate a Cloudformation stack from the AWS Console
 ![InstallHome](Installation_Images/\create_stack.png) 
 

3.	Select the cfn_create_mu_master.json template as your template selection
 ![InstallHome](Installation_Images/\start_cfn.png) 
 
4.	 You’ll see a full set of parameters needed to create a Cloudamatic Mu Master.  Fill in the required parameters from your cheat sheet
 ![InstallHome](Installation_Images/\cfn_params.png) 
5.	Click through the remaining launch steps until your master is complete
6.	It takes about 35 minutes to construct a Cloudamatic Mu Master.  At that point view the output tab to view the access URLs for your new master:
 
 ![InstallHome](Installation_Images/\cfn_outputs.png) 

The [Install Home](https://github.com/cloudamatic/mu/wiki/Install_Home) page illustrates how you can verify your master is correctly set up for deployment.