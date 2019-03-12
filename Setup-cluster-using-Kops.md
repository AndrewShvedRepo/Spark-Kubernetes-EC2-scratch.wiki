![Kops](https://github.com/kubernetes/kops/blob/master/docs/img/logo.jpg)
Kops Runs only on:
* Mac
* Linux

1. Spin up EC2 with Ubuntu image and make sure you can connect to it via ssh
```sh
ssh -i "kubernates.pem" ubuntu@address.us-east-2.compute.amazonaws.com
```
or use Putty from Windows.

2. Download Kops
```sh
curl -LO https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64
chmod +x kops-linux-amd64
sudo mv kops-linux-amd64 /usr/local/bin/kops
```
3. Install [AWSCLI](https://aws.amazon.com/cli/) and its prerequisites
```sh
sudo apt update
sudo apt install python3-pip
sudo pip3 install awscli
aws
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
```
4. with Admin/power user execute the following commands to create **user kops in kops group** with the required policies attached to the group. 
```sh
aws iam create-group --group-name kops
aws iam attach-group-policy --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess --group-name kops
aws iam attach-group-policy --policy-arn arn:aws:iam::aws:policy/AmazonRoute53FullAccess --group-name kops
aws iam attach-group-policy --policy-arn arn:aws:iam::aws:policy/AmazonS3FullAccess --group-name kops
aws iam attach-group-policy --policy-arn arn:aws:iam::aws:policy/IAMFullAccess --group-name kops
aws iam attach-group-policy --policy-arn arn:aws:iam::aws:policy/AmazonVPCFullAccess --group-name kops

aws iam create-user --user-name kops
aws iam add-user-to-group --user-name kops --group-name kops
aws iam create-access-key --user-name kops
```
