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
}