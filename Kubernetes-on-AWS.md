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
#3.resource define object VVVVVVVV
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
