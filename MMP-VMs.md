# How to SSH into our Amazon Web Services VMs

## Last Known Running Servers
MissingManPages - Connor @ 52.27.147.194
MissingManPages - Reed @ 52.26.200.100
MissingManPages - 00J0 @ 52.10.243.147

## SSH
e.g. ssh -i MMP_AWSj0_0.pem ubuntu@52.10.243.147
//if system cannot find your .pem you may need to change the permissions (chmod 400 *.pem) or change directory to the location containing the *.pem file.
