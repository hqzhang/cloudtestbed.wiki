Terraform Tutorial

#0. Variable define variable
```
variable "control_count" { default = 1 }
Usage: "${var.control_count}"
```
#1.Provider define provider
```
provider "aws" {
  region = "${var.region}"
}
Usage:no
```
#2.variable define variableVVVVVV
```
variable "control_count" { default = 1 }
Usage: "${var.control_count}"
```
#3.resource declare and define object VVVVVVVV
```
resource "aws_route53_zone" "primary" {
  name = "wavecloud.com"
}
Usage:"${aws_route53_zone.primary.zone_id}"
```
#4.output define variable with print
```
output "aws_hosted_zone" {
  value = "${aws_route53_zone.primary.zone_id}"
}
Usage:no
```
#5. Module define code reuseVVVV
```
module "ssh-key" {
  source ="./terraform/aws/ssh"
  short_name = "${var.short_name}"
}
subdirectory:
resource "aws_key_pair" "deployer" {
  key_name = "key-${var.short_name}"
  public_key = "${file(var.ssh_key)}"
}
Usage: module.ssh-key.aws_key_pair.deployer
```
#Terraform Item List
```
├── hostedzone
│   └── main.tf
├── iam
│   └── main.tf
├── instance
│   └── main.tf
├── route53
│   └── dns
│       └── main.tf
├── security_groups
│   └── main.tf
├── ssh
│   ├── main.tf
│   ├── terraform.tfstate
│   └── terraform.tfstate.backup
├── terraform.tfstate
├── terraform.tfstate.backup
└── vpc
    └── main.tf
```
#1. route53_zone
```
resource "aws_route53_zone" "primary" {
  name = "${var.dns_domain}"
}
```
#2. ssh-key
```
variable "ssh_key" {default = "~/.ssh/id_rsa.pub"}
resource "aws_key_pair" "deployer" {
  short_name = "${var.short_name}"
  key_name = "key-${var.short_name}"
  public_key = "${file(var.ssh_key)}"
}
output "ssh_key_name" {
        value = "${aws_key_pair.deployer.key_name}"
}
```
#3. router53
```
resource "aws_route53_record" "dns-control" {
  count = "${var.control_count}"
  zone_id = "${var.hosted_zone_id}"
  records = ["${element(split(",", var.control_ips), count.index)}"]
  name = "${var.short_name}-control-${format("%02d", count.index+1)}.node.${var.domain}"
  type = "A"
  ttl = 60
}

# group records
resource "aws_route53_record" "dns-control-group" {
  count = "${var.control_count}"
  zone_id = "${var.hosted_zone_id}"
  name = "${var.control_subdomain}${var.subdomain}.${var.domain}"
  records = ["${split(",", var.control_ips)}"]
  type = "A"
  ttl = 60
}

output "control_fqdn" {
  value = "${join(",", aws_route53_record.dns-control.*.fqdn)}"
}
```
#4. network vpc
```
resource "aws_vpc" "main" {
  cidr_block = "${var.vpc_cidr}"
  enable_dns_hostnames = true
  tags = {
    Name = "${var.long_name}"
    KubernetesCluster = "${var.short_name}"
  }
}
resource "aws_subnet" "main" {
  vpc_id = "${aws_vpc.main.id}"
  count = "${length(split(",", var.availability_zones))}"
  cidr_block = "${lookup(var.cidr_blocks, "az${count.index}")}"
  availability_zone = "${var.region}${element(split(",", var.availability_zones), count.index)}"
  tags = {
    Name = "${var.long_name}"
    KubernetesCluster = "${var.short_name}"
  }
}
resource "aws_internet_gateway" "main" {
  vpc_id = "${aws_vpc.main.id}"
  tags = {
    Name = "${var.long_name}"
    KubernetesCluster = "${var.short_name}"
  }
}
resource "aws_route_table" "main" {
  vpc_id = "${aws_vpc.main.id}"
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = "${aws_internet_gateway.main.id}"
  }
  tags = {
    Name = "${var.long_name}"
    KubernetesCluster = "${var.short_name}"
  }
}
resource "aws_main_route_table_association" "main" {
  vpc_id = "${aws_vpc.main.id}"
  route_table_id = "${aws_route_table.main.id}"
}
resource "aws_route_table_association" "main" {
  count = "${length(split(",", var.availability_zones))}"
  subnet_id = "${element(aws_subnet.main.*.id, count.index)}"
  route_table_id = "${aws_route_table.main.id}"
}

output "availability_zones" {
  value = "${join(",",aws_subnet.main.*.availability_zone)}"
}
output "subnet_ids" {
   value = "${join(",",aws_subnet.main.*.id)}"
}
output "default_security_group" {
  value = "${aws_vpc.main.default_security_group_id}"
}
output "vpc_id" {
  value = "${aws_vpc.main.id}"
}
```
#5. iam profile
```
resource "aws_iam_instance_profile" "control_profile" {
  name = "${var.short_name}-control-profile"
  role = "${aws_iam_role.control_role.name}"
}
resource "aws_iam_role_policy" "control_policy" {
  name = "${var.short_name}-control-policy"
  role = "${aws_iam_role.control_role.id}"
  policy = <<EOF
{ 
  "Version": "2012-10-17",
  "Statement": [
    { 
      "Effect": "Allow",
      "Action": ["ec2:*"],
      "Resource": ["*"]
    },
    { 
      "Effect": "Allow",
      "Action": ["elasticloadbalancing:*"],
      "Resource": ["*"]
    },
    { 
      "Effect": "Allow",
      "Action": ["route53:*"],
      "Resource": ["*"]
    }
  ]
}
EOF
}
resource "aws_iam_role" "control_role" {
  name = "${var.short_name}-control-role"
  assume_role_policy = <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
}
output "control_iam_instance_profile" {
  value = "${aws_iam_instance_profile.control_profile.name}"
}
```
#6. route53
```
```
#7. instance
```
```
