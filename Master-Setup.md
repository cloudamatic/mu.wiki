Here's how to create a Platform.mu master in an Amazon AWS account.  Most of the steps involve setting up the account to contain all the security and operational artifacts the master needs -- setting up the master itself is very straightforward.  

Note that a Mu master doesn't have to run in AWS, but that's the currently tested and supported configuration.  In theory a Mu master can run anywhere that it can issue appropriate provisioning calls to its target environment.

# Setting up the AWS Account
You'll need an AWS account with a few artifacts that give the Mu master and the deployments it creates the permissions it needs.

##Create Policies and Roles
Mu needs a pair of security configurations -- one to grant privileges to the Mu master to carry out AWS operations, and the other to create a baseline set of permissions that nodes can carry out once provisioned by the master.

Both configurations may vary across use cases, so feel free to tailor to create policies that suit your situation.  In this example we'll use a very expansive policy that lets the Mu master do any AWS operation in its account, and a more restricted policy that lets nodes do a key subset of operations typical of node configurations.

Note that while a Mu master keeps its configuration, the node security configuration is a starting point for all nodes, and can be modified by means of deployment descriptors.

###Create Master Role
AWS uses the concept of Roles to manage what instances can do.  Roles are preferred to giving instances actual AWS credentials for a number of reasons, chief among which is freedom from storing credentials on an instance.

AWS roles reference AWS Policies, which in turn contain JSON-based policy language defining resources and permissions.  See Amazon Documentation for a detailed description of [roles](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) and [policies](http://docs.aws.amazon.com/IAM/latest/UserGuide/PoliciesOverview.html).



* Identify or create an AWS Policy
* 


```{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageVolumePolicy",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateTags",
        "ec2:CreateVolume",
        "ec2:AttachVolume",
        "ec2:DetachVolume",
        "ec2:DescribeInstanceAttribute",
        "ec2:DescribeVolumeAttribute",
        "ec2:DescribeVolumeStatus",
        "ec2:DescribeVolumes"
      ],
      "Resource": [
        "*"
      ]
    }
  ]
}```

```{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Backup Bucket Policy",
      "Effect": "Allow",
      "Action": [
        "s3:*"
      ],
      "Resource": [
        "arn:aws:s3:::etco-testdrive-backup", "arn:aws:s3:::etco-testdrive-backup/*"
      ]
    }
  ]
}```

* Create role with policy
* Launch with Role, correct AMI, t2.med or better
* Select a valid VPC
* Open a port to yourself
* Select a certificate
* Associate an EIP
* SSH in
* Get the install
* Fill the parms
* Run the script
* Source the environment
* Run 