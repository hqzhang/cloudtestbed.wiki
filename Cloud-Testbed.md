Last login: Sun Sep 24 16:04:40 from ::1
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/
aws.tf           iam/             instance/        route53/         security_groups/ ssh/             vpc/             
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/security_groups/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/route53/dns/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/iam/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ tree
.
├── -1
├── 0
├── 1
├── 2
├── 20
├── 22
├── 3
├── 4400
├── 443
├── 5
├── 5050
├── 6
├── 7
├── 80
├── 8080
├── 8500
├── <computed>
├── Allow\ inbound\ traffic\ for\ control\ nodes
├── Allow\ inbound\ traffic\ for\ worker\ nodes
├── README
├── ami-d2c924b2
├── aws-us-west-2
├── aws.tf
├── centos
├── control
├── false
├── gp2
├── icmp
├── igw-922468f5
├── key-mantl
├── m3.medium
├── mantl
├── mantl-control
├── mantl-control-01
├── mantl-control-profile
├── mantl-ui
├── mantl-worker
├── rtb-e8d20491
├── sg-75519308
├── sg-8b5795f6
├── sg-c05795bd
├── subnet-1402dd5c
├── subnet-8b2b95ed
├── subnet-eb6f2cb0
├── tcp
├── terraform
│   ├── aws
│   │   ├── aws.tf
│   │   ├── iam
│   │   │   └── main.tf
│   │   ├── instance
│   │   │   └── main.tf
│   │   ├── route53
│   │   │   └── dns
│   │   │       └── main.tf
│   │   ├── security_groups
│   │   │   └── main.tf
│   │   ├── ssh
│   │   │   └── main.tf
│   │   └── vpc
│   │       └── main.tf
│   ├── aws.sample.tf
│   ├── clc
│   │   └── node
│   │       └── main.tf
│   ├── clc.sample.tf
│   ├── cloudflare
│   │   ├── dns-instance
│   │   │   └── main.tf
│   │   ├── dns-roundrobin
│   │   │   └── main.tf
│   │   └── main.tf
│   ├── digitalocean
│   │   ├── instance
│   │   │   └── main.tf
│   │   └── keypair
│   │       └── main.tf
│   ├── digitalocean.sample.tf
│   ├── dnsimple
│   │   └── dns
│   │       └── main.tf
│   ├── gce
│   │   ├── dns
│   │   │   └── main.tf
│   │   ├── gce-init.sh
│   │   ├── gce.tf
│   │   ├── instance
│   │   │   └── main.tf
│   │   ├── lb
│   │   │   └── main.tf
│   │   └── network
│   │       └── main.tf
│   ├── gce.sample.tf
│   ├── openstack
│   │   ├── floating-ip
│   │   │   └── main.tf
│   │   ├── instance
│   │   │   └── main.tf
│   │   ├── keypair
│   │   │   └── main.tf
│   │   ├── keypair_v2
│   │   │   └── main.tf
│   │   └── network
│   │       └── main.tf
│   ├── openstack-modules.sample.tf
│   ├── softlayer
│   │   ├── hosts
│   │   │   └── main.tf
│   │   └── keypair
│   │       └── main.tf
│   ├── softlayer.sample.tf
│   ├── triton
│   │   ├── instance
│   │   │   └── main.tf
│   │   ├── keypair
│   │   │   └── main.tf
│   │   └── network
│   │       └── main.tf
│   ├── triton.sample.tf
│   ├── vsphere
│   │   └── main.tf
│   └── vsphere.sample.tf
├── terraform.tfstate
├── terraform.tfstate.backup
├── true
└── vpc-5699f030

38 directories, 88 files
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ tree aws
aws [error opening dir]

0 directories, 0 files
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ tree terraform/aws
terraform/aws
├── aws.tf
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
│   └── main.tf
└── vpc
    └── main.tf

7 directories, 7 files
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/vpc/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/ssh/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/security_groups/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/security_groups/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform destroy
Failed to load root config module: Error loading modules: module iam-profiles: Error parsing .terraform/modules/20fed1abb375736e36168893ebccd2cf/main.tf: object expected closing RBRACE got: EOF
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform apply
Failed to load root config module: Error loading modules: module iam-profiles: Error parsing .terraform/modules/20fed1abb375736e36168893ebccd2cf/main.tf: object expected closing RBRACE got: EOF
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform get
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/vpc
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/security_groups
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/iam
Error loading modules: module iam-profiles: Error parsing .terraform/modules/20fed1abb375736e36168893ebccd2cf/main.tf: object expected closing RBRACE got: EOF
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ rm .terraform/
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform get
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/vpc
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/security_groups
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/iam
Error loading modules: module iam-profiles: Error parsing .terraform/modules/20fed1abb375736e36168893ebccd2cf/main.tf: object expected closing RBRACE got: EOF
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/iam/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform get
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/vpc
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/security_groups
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/iam
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/route53/dns
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform destroy
Do you really want to destroy?
  Terraform will delete all your managed infrastructure.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes

1 error(s) occurred:

* module root: resource 'aws_instance.control_node' config: ui_security_group is not a valid output for module security-groups
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform plan
1 error(s) occurred:

* module root: resource 'aws_instance.control_node' config: ui_security_group is not a valid output for module security-groups
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/security_groups/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform plan
1 error(s) occurred:

* module root: resource 'aws_instance.control_node' config: ui_security_group is not a valid output for module security-groups
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ fg ui_security_grou
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: nodes: No such file or directory
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: worker: No such file or directory
grep: nodes: No such file or directory
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ fg ui_security_groug
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: nodes: No such file or directory
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: worker: No such file or directory
grep: nodes: No such file or directory
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ fg ui_security_group
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: nodes: No such file or directory
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: worker: No such file or directory
grep: nodes: No such file or directory
./aws.tf:90:  vpc_security_group_ids = [ "${split(",", "${module.vpc.default_security_group},${module.security-groups.ui_security_group},${module.security-groups.control_security_group}")}"]
./terraform/aws/aws.tf:475:output "ui_security_group" {
./terraform/aws/security_groups/main.tf:186:#output "ui_security_group" {
./terraform/aws.sample.tf:93:  security_group_ids = "${module.vpc.default_security_group},${module.security-groups.ui_security_group},${module.security-groups.control_security_group}"
./terraform/aws.sample.tf:97:  #security_group_ids = "${terraform_remote_state.vpc.output.default_security_group},${module.security-groups.ui_security_group},${module.security-groups.control_security_group}"
./terraform.tfstate:268:                "ui_security_group": {
./terraform.tfstate.backup:250:                "ui_security_group": {
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ rm terraform.tfstate
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ rm terraform.tfstate.backup 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform get
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/vpc
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/security_groups
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/iam
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/route53/dns
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform plan
1 error(s) occurred:

* module root: resource 'aws_instance.control_node' config: ui_security_group is not a valid output for module security-groups
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ fg ui_security_group
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: nodes: No such file or directory
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: worker: No such file or directory
grep: nodes: No such file or directory
./aws.tf:90:  vpc_security_group_ids = [ "${split(",", "${module.vpc.default_security_group},${module.security-groups.ui_security_group},${module.security-groups.control_security_group}")}"]
./terraform/aws/aws.tf:475:output "ui_security_group" {
./terraform/aws/security_groups/main.tf:186:#output "ui_security_group" {
./terraform/aws.sample.tf:93:  security_group_ids = "${module.vpc.default_security_group},${module.security-groups.ui_security_group},${module.security-groups.control_security_group}"
./terraform/aws.sample.tf:97:  #security_group_ids = "${terraform_remote_state.vpc.output.default_security_group},${module.security-groups.ui_security_group},${module.security-groups.control_security_group}"
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/security_groups/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform plan
Refreshing Terraform state in-memory prior to plan...
The refreshed state will be used to calculate this plan, but will not be
persisted to local or remote state storage.

The Terraform execution plan has been generated and is shown below.
Resources are shown in alphabetical order for quick scanning. Green resources
will be created (or destroyed and then created if an existing resource
exists), yellow resources are being changed in-place, and red resources
will be destroyed. Cyan entries are data sources to be read.

Note: You didn't specify an "-out" parameter to save this plan, so when
"apply" is called, Terraform can't guarantee this is what will execute.

+ aws_instance.control_node
    ami:                                       "ami-d2c924b2"
    associate_public_ip_address:               "true"
    availability_zone:                         "<computed>"
    ebs_block_device.#:                        "<computed>"
    ephemeral_block_device.#:                  "<computed>"
    iam_instance_profile:                      "mantl-control-profile"
    instance_state:                            "<computed>"
    instance_type:                             "m3.medium"
    ipv6_address_count:                        "<computed>"
    ipv6_addresses.#:                          "<computed>"
    key_name:                                  "${aws_key_pair.deployer.id}"
    network_interface.#:                       "<computed>"
    network_interface_id:                      "<computed>"
    placement_group:                           "<computed>"
    primary_network_interface_id:              "<computed>"
    private_dns:                               "<computed>"
    private_ip:                                "<computed>"
    public_dns:                                "<computed>"
    public_ip:                                 "<computed>"
    root_block_device.#:                       "1"
    root_block_device.0.delete_on_termination: "true"
    root_block_device.0.iops:                  "<computed>"
    root_block_device.0.volume_size:           "20"
    root_block_device.0.volume_type:           "gp2"
    security_groups.#:                         "<computed>"
    source_dest_check:                         "true"
    subnet_id:                                 "${element(split(\",\", \"${module.vpc.subnet_ids}\"), count.index)}"
    tags.%:                                    "5"
    tags.KubernetesCluster:                    "mantl"
    tags.Name:                                 "mantl-control-01"
    tags.dc:                                   "aws-us-west-2"
    tags.role:                                 "control"
    tags.sshUser:                              "centos"
    tenancy:                                   "<computed>"
    volume_tags.%:                             "<computed>"
    vpc_security_group_ids.#:                  "<computed>"

+ aws_key_pair.deployer
    fingerprint: "<computed>"
    key_name:    "key-mantl"
    public_key:  "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDh/pa8IkN1vfFIIgjYoD0pTd7QQvzNpG9aI80xGdX+CukGiHl1tFDDDz8atE/3pT25zGhXqlryl2yB54iknP48eiIpg8Pgn5zrNNbeJqBhIFmpuLIMPKpgnSSnYUoqGeCGiTWwEnQM2DRJt8RDvQch6Akw3+XiUhc4PlYDGzU4CptuDLz03PJGg85tEQA+4Kthr5mu16rtr0jg1VumLhs67d54ZVPI0HnK5Nc3a4qXvEtqPwYq7ecaPE7AqWb/UJshakKp05OjL6JXExAviIZ8Tro2GJMj3hfQA4rdnWSQ599lwm/crJXG5fLfdxVTkyQVQCGq/c3FKvpXtR5eL26p hongqizhang@hongqis-MacBook-Pro.local"

+ module.iam-profiles.aws_iam_instance_profile.control_profile
    arn:         "<computed>"
    create_date: "<computed>"
    name:        "mantl-control-profile"
    path:        "/"
    role:        "mantl-control-role"
    roles.#:     "<computed>"
    unique_id:   "<computed>"

+ module.iam-profiles.aws_iam_role.control_role
    arn:                "<computed>"
    assume_role_policy: "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Principal\": { \"Service\": \"ec2.amazonaws.com\"},\n      \"Action\": \"sts:AssumeRole\"\n    }\n  ]\n}\n"
    create_date:        "<computed>"
    name:               "mantl-control-role"
    path:               "/"
    unique_id:          "<computed>"

+ module.iam-profiles.aws_iam_role_policy.control_policy
    name:   "mantl-control-policy"
    policy: "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"ec2:*\"],\n      \"Resource\": [\"*\"]\n    },\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"elasticloadbalancing:*\"],\n      \"Resource\": [\"*\"]\n    },\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"route53:*\"],\n      \"Resource\": [\"*\"]\n    }\n  ]\n}\n"
    role:   "${aws_iam_role.control_role.id}"

+ module.vpc.aws_internet_gateway.main
    tags.%:                 "2"
    tags.KubernetesCluster: "mantl"
    tags.Name:              "mantl"
    vpc_id:                 "${aws_vpc.main.id}"

+ module.vpc.aws_main_route_table_association.main
    original_route_table_id: "<computed>"
    route_table_id:          "${aws_route_table.main.id}"
    vpc_id:                  "${aws_vpc.main.id}"

+ module.vpc.aws_route_table.main
    route.#:                                     "1"
    route.~2669911383.cidr_block:                "0.0.0.0/0"
    route.~2669911383.egress_only_gateway_id:    ""
    route.~2669911383.gateway_id:                "${aws_internet_gateway.main.id}"
    route.~2669911383.instance_id:               ""
    route.~2669911383.ipv6_cidr_block:           ""
    route.~2669911383.nat_gateway_id:            ""
    route.~2669911383.network_interface_id:      ""
    route.~2669911383.vpc_peering_connection_id: ""
    tags.%:                                      "2"
    tags.KubernetesCluster:                      "mantl"
    tags.Name:                                   "mantl"
    vpc_id:                                      "${aws_vpc.main.id}"

+ module.vpc.aws_route_table_association.main.0
    route_table_id: "${aws_route_table.main.id}"
    subnet_id:      "${element(aws_subnet.main.*.id, count.index)}"

+ module.vpc.aws_route_table_association.main.1
    route_table_id: "${aws_route_table.main.id}"
    subnet_id:      "${element(aws_subnet.main.*.id, count.index)}"

+ module.vpc.aws_route_table_association.main.2
    route_table_id: "${aws_route_table.main.id}"
    subnet_id:      "${element(aws_subnet.main.*.id, count.index)}"

+ module.vpc.aws_subnet.main.0
    assign_ipv6_address_on_creation: "false"
    availability_zone:               "us-west-2a"
    cidr_block:                      "10.1.1.0/24"
    ipv6_cidr_block:                 "<computed>"
    ipv6_cidr_block_association_id:  "<computed>"
    map_public_ip_on_launch:         "false"
    tags.%:                          "2"
    tags.KubernetesCluster:          "mantl"
    tags.Name:                       "mantl"
    vpc_id:                          "${aws_vpc.main.id}"

+ module.vpc.aws_subnet.main.1
    assign_ipv6_address_on_creation: "false"
    availability_zone:               "us-west-2b"
    cidr_block:                      "10.1.2.0/24"
    ipv6_cidr_block:                 "<computed>"
    ipv6_cidr_block_association_id:  "<computed>"
    map_public_ip_on_launch:         "false"
    tags.%:                          "2"
    tags.KubernetesCluster:          "mantl"
    tags.Name:                       "mantl"
    vpc_id:                          "${aws_vpc.main.id}"

+ module.vpc.aws_subnet.main.2
    assign_ipv6_address_on_creation: "false"
    availability_zone:               "us-west-2c"
    cidr_block:                      "10.1.3.0/24"
    ipv6_cidr_block:                 "<computed>"
    ipv6_cidr_block_association_id:  "<computed>"
    map_public_ip_on_launch:         "false"
    tags.%:                          "2"
    tags.KubernetesCluster:          "mantl"
    tags.Name:                       "mantl"
    vpc_id:                          "${aws_vpc.main.id}"

+ module.vpc.aws_vpc.main
    assign_generated_ipv6_cidr_block: "false"
    cidr_block:                       "10.1.0.0/21"
    default_network_acl_id:           "<computed>"
    default_route_table_id:           "<computed>"
    default_security_group_id:        "<computed>"
    dhcp_options_id:                  "<computed>"
    enable_classiclink:               "<computed>"
    enable_dns_hostnames:             "true"
    enable_dns_support:               "true"
    instance_tenancy:                 "<computed>"
    ipv6_association_id:              "<computed>"
    ipv6_cidr_block:                  "<computed>"
    main_route_table_id:              "<computed>"
    tags.%:                           "2"
    tags.KubernetesCluster:           "mantl"
    tags.Name:                        "mantl"

+ module.security-groups.aws_security_group.control
    description:                           "Allow inbound traffic for control nodes"
    egress.#:                              "<computed>"
    ingress.#:                             "6"
    ingress.137880784.cidr_blocks.#:       "1"
    ingress.137880784.cidr_blocks.0:       "0.0.0.0/0"
    ingress.137880784.from_port:           "5050"
    ingress.137880784.ipv6_cidr_blocks.#:  "0"
    ingress.137880784.protocol:            "tcp"
    ingress.137880784.security_groups.#:   "0"
    ingress.137880784.self:                "false"
    ingress.137880784.to_port:             "5050"
    ingress.1799340084.cidr_blocks.#:      "1"
    ingress.1799340084.cidr_blocks.0:      "0.0.0.0/0"
    ingress.1799340084.from_port:          "-1"
    ingress.1799340084.ipv6_cidr_blocks.#: "0"
    ingress.1799340084.protocol:           "icmp"
    ingress.1799340084.security_groups.#:  "0"
    ingress.1799340084.self:               "false"
    ingress.1799340084.to_port:            "-1"
    ingress.2541437006.cidr_blocks.#:      "1"
    ingress.2541437006.cidr_blocks.0:      "0.0.0.0/0"
    ingress.2541437006.from_port:          "22"
    ingress.2541437006.ipv6_cidr_blocks.#: "0"
    ingress.2541437006.protocol:           "tcp"
    ingress.2541437006.security_groups.#:  "0"
    ingress.2541437006.self:               "false"
    ingress.2541437006.to_port:            "22"
    ingress.3482902040.cidr_blocks.#:      "1"
    ingress.3482902040.cidr_blocks.0:      "0.0.0.0/0"
    ingress.3482902040.from_port:          "8500"
    ingress.3482902040.ipv6_cidr_blocks.#: "0"
    ingress.3482902040.protocol:           "tcp"
    ingress.3482902040.security_groups.#:  "0"
    ingress.3482902040.self:               "false"
    ingress.3482902040.to_port:            "8500"
    ingress.516175195.cidr_blocks.#:       "1"
    ingress.516175195.cidr_blocks.0:       "0.0.0.0/0"
    ingress.516175195.from_port:           "8080"
    ingress.516175195.ipv6_cidr_blocks.#:  "0"
    ingress.516175195.protocol:            "tcp"
    ingress.516175195.security_groups.#:   "0"
    ingress.516175195.self:                "false"
    ingress.516175195.to_port:             "8080"
    ingress.871967094.cidr_blocks.#:       "1"
    ingress.871967094.cidr_blocks.0:       "0.0.0.0/0"
    ingress.871967094.from_port:           "4400"
    ingress.871967094.ipv6_cidr_blocks.#:  "0"
    ingress.871967094.protocol:            "tcp"
    ingress.871967094.security_groups.#:   "0"
    ingress.871967094.self:                "false"
    ingress.871967094.to_port:             "4400"
    name:                                  "mantl-control"
    owner_id:                              "<computed>"
    tags.%:                                "1"
    tags.KubernetesCluster:                "mantl"
    vpc_id:                                "${var.vpc_id}"

+ module.security-groups.aws_security_group.ui
    description:                           "Allow inbound traffic for Mantl UI"
    egress.#:                              "<computed>"
    ingress.#:                             "3"
    ingress.2214680975.cidr_blocks.#:      "1"
    ingress.2214680975.cidr_blocks.0:      "0.0.0.0/0"
    ingress.2214680975.from_port:          "80"
    ingress.2214680975.ipv6_cidr_blocks.#: "0"
    ingress.2214680975.protocol:           "tcp"
    ingress.2214680975.security_groups.#:  "0"
    ingress.2214680975.self:               "false"
    ingress.2214680975.to_port:            "80"
    ingress.2617001939.cidr_blocks.#:      "1"
    ingress.2617001939.cidr_blocks.0:      "0.0.0.0/0"
    ingress.2617001939.from_port:          "443"
    ingress.2617001939.ipv6_cidr_blocks.#: "0"
    ingress.2617001939.protocol:           "tcp"
    ingress.2617001939.security_groups.#:  "0"
    ingress.2617001939.self:               "false"
    ingress.2617001939.to_port:            "443"
    ingress.3482902040.cidr_blocks.#:      "1"
    ingress.3482902040.cidr_blocks.0:      "0.0.0.0/0"
    ingress.3482902040.from_port:          "8500"
    ingress.3482902040.ipv6_cidr_blocks.#: "0"
    ingress.3482902040.protocol:           "tcp"
    ingress.3482902040.security_groups.#:  "0"
    ingress.3482902040.self:               "false"
    ingress.3482902040.to_port:            "8500"
    name:                                  "mantl-ui"
    owner_id:                              "<computed>"
    tags.%:                                "1"
    tags.KubernetesCluster:                "mantl"
    vpc_id:                                "${var.vpc_id}"

+ module.route53.aws_route53_record.dns-control
    fqdn:      "<computed>"
    name:      "mantl-control-01.node.hongqi.com"
    records.#: "<computed>"
    ttl:       "60"
    type:      "A"
    zone_id:   "Z15OHQVEEQ76RR"

+ module.route53.aws_route53_record.dns-control-group
    fqdn:      "<computed>"
    name:      "control.dev.hongqi.com"
    records.#: "<computed>"
    ttl:       "60"
    type:      "A"
    zone_id:   "Z15OHQVEEQ76RR"


Plan: 19 to add, 0 to change, 0 to destroy.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform apply
aws_key_pair.deployer: Creating...
  fingerprint: "" => "<computed>"
  key_name:    "" => "key-mantl"
  public_key:  "" => "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDh/pa8IkN1vfFIIgjYoD0pTd7QQvzNpG9aI80xGdX+CukGiHl1tFDDDz8atE/3pT25zGhXqlryl2yB54iknP48eiIpg8Pgn5zrNNbeJqBhIFmpuLIMPKpgnSSnYUoqGeCGiTWwEnQM2DRJt8RDvQch6Akw3+XiUhc4PlYDGzU4CptuDLz03PJGg85tEQA+4Kthr5mu16rtr0jg1VumLhs67d54ZVPI0HnK5Nc3a4qXvEtqPwYq7ecaPE7AqWb/UJshakKp05OjL6JXExAviIZ8Tro2GJMj3hfQA4rdnWSQ599lwm/crJXG5fLfdxVTkyQVQCGq/c3FKvpXtR5eL26p hongqizhang@hongqis-MacBook-Pro.local"
module.vpc.aws_vpc.main: Creating...
  assign_generated_ipv6_cidr_block: "" => "false"
  cidr_block:                       "" => "10.1.0.0/21"
  default_network_acl_id:           "" => "<computed>"
  default_route_table_id:           "" => "<computed>"
  default_security_group_id:        "" => "<computed>"
  dhcp_options_id:                  "" => "<computed>"
  enable_classiclink:               "" => "<computed>"
  enable_dns_hostnames:             "" => "true"
  enable_dns_support:               "" => "true"
  instance_tenancy:                 "" => "<computed>"
  ipv6_association_id:              "" => "<computed>"
  ipv6_cidr_block:                  "" => "<computed>"
  main_route_table_id:              "" => "<computed>"
  tags.%:                           "" => "2"
  tags.KubernetesCluster:           "" => "mantl"
  tags.Name:                        "" => "mantl"
module.iam-profiles.aws_iam_role.control_role: Creating...
  arn:                "" => "<computed>"
  assume_role_policy: "" => "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Principal\": { \"Service\": \"ec2.amazonaws.com\"},\n      \"Action\": \"sts:AssumeRole\"\n    }\n  ]\n}\n"
  create_date:        "" => "<computed>"
  name:               "" => "mantl-control-role"
  path:               "" => "/"
  unique_id:          "" => "<computed>"
module.vpc.aws_vpc.main: Creation complete (ID: vpc-711d7517)
module.vpc.aws_subnet.main.1: Creating...
  assign_ipv6_address_on_creation: "" => "false"
  availability_zone:               "" => "us-west-2b"
  cidr_block:                      "" => "10.1.2.0/24"
  ipv6_cidr_block:                 "" => "<computed>"
  ipv6_cidr_block_association_id:  "" => "<computed>"
  map_public_ip_on_launch:         "" => "false"
  tags.%:                          "" => "2"
  tags.KubernetesCluster:          "" => "mantl"
  tags.Name:                       "" => "mantl"
  vpc_id:                          "" => "vpc-711d7517"
module.vpc.aws_subnet.main.2: Creating...
  assign_ipv6_address_on_creation: "" => "false"
  availability_zone:               "" => "us-west-2c"
  cidr_block:                      "" => "10.1.3.0/24"
  ipv6_cidr_block:                 "" => "<computed>"
  ipv6_cidr_block_association_id:  "" => "<computed>"
  map_public_ip_on_launch:         "" => "false"
  tags.%:                          "" => "2"
  tags.KubernetesCluster:          "" => "mantl"
  tags.Name:                       "" => "mantl"
  vpc_id:                          "" => "vpc-711d7517"
module.vpc.aws_internet_gateway.main: Creating...
  tags.%:                 "0" => "2"
  tags.KubernetesCluster: "" => "mantl"
  tags.Name:              "" => "mantl"
  vpc_id:                 "" => "vpc-711d7517"
module.vpc.aws_subnet.main.0: Creating...
  assign_ipv6_address_on_creation: "" => "false"
  availability_zone:               "" => "us-west-2a"
  cidr_block:                      "" => "10.1.1.0/24"
  ipv6_cidr_block:                 "" => "<computed>"
  ipv6_cidr_block_association_id:  "" => "<computed>"
  map_public_ip_on_launch:         "" => "false"
  tags.%:                          "" => "2"
  tags.KubernetesCluster:          "" => "mantl"
  tags.Name:                       "" => "mantl"
  vpc_id:                          "" => "vpc-711d7517"
module.security-groups.aws_security_group.ui: Creating...
  description:                           "" => "Allow inbound traffic for Mantl UI"
  egress.#:                              "" => "<computed>"
  ingress.#:                             "" => "3"
  ingress.2214680975.cidr_blocks.#:      "" => "1"
  ingress.2214680975.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.2214680975.from_port:          "" => "80"
  ingress.2214680975.ipv6_cidr_blocks.#: "" => "0"
  ingress.2214680975.protocol:           "" => "tcp"
  ingress.2214680975.security_groups.#:  "" => "0"
  ingress.2214680975.self:               "" => "false"
  ingress.2214680975.to_port:            "" => "80"
  ingress.2617001939.cidr_blocks.#:      "" => "1"
  ingress.2617001939.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.2617001939.from_port:          "" => "443"
  ingress.2617001939.ipv6_cidr_blocks.#: "" => "0"
  ingress.2617001939.protocol:           "" => "tcp"
  ingress.2617001939.security_groups.#:  "" => "0"
  ingress.2617001939.self:               "" => "false"
  ingress.2617001939.to_port:            "" => "443"
  ingress.3482902040.cidr_blocks.#:      "" => "1"
  ingress.3482902040.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.3482902040.from_port:          "" => "8500"
  ingress.3482902040.ipv6_cidr_blocks.#: "" => "0"
  ingress.3482902040.protocol:           "" => "tcp"
  ingress.3482902040.security_groups.#:  "" => "0"
  ingress.3482902040.self:               "" => "false"
  ingress.3482902040.to_port:            "" => "8500"
  name:                                  "" => "mantl-ui"
  owner_id:                              "" => "<computed>"
  tags.%:                                "" => "1"
  tags.KubernetesCluster:                "" => "mantl"
  vpc_id:                                "" => "vpc-711d7517"
module.security-groups.aws_security_group.control: Creating...
  description:                           "" => "Allow inbound traffic for control nodes"
  egress.#:                              "" => "<computed>"
  ingress.#:                             "" => "6"
  ingress.137880784.cidr_blocks.#:       "" => "1"
  ingress.137880784.cidr_blocks.0:       "" => "0.0.0.0/0"
  ingress.137880784.from_port:           "" => "5050"
  ingress.137880784.ipv6_cidr_blocks.#:  "" => "0"
  ingress.137880784.protocol:            "" => "tcp"
  ingress.137880784.security_groups.#:   "" => "0"
  ingress.137880784.self:                "" => "false"
  ingress.137880784.to_port:             "" => "5050"
  ingress.1799340084.cidr_blocks.#:      "" => "1"
  ingress.1799340084.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.1799340084.from_port:          "" => "-1"
  ingress.1799340084.ipv6_cidr_blocks.#: "" => "0"
  ingress.1799340084.protocol:           "" => "icmp"
  ingress.1799340084.security_groups.#:  "" => "0"
  ingress.1799340084.self:               "" => "false"
  ingress.1799340084.to_port:            "" => "-1"
  ingress.2541437006.cidr_blocks.#:      "" => "1"
  ingress.2541437006.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.2541437006.from_port:          "" => "22"
  ingress.2541437006.ipv6_cidr_blocks.#: "" => "0"
  ingress.2541437006.protocol:           "" => "tcp"
  ingress.2541437006.security_groups.#:  "" => "0"
  ingress.2541437006.self:               "" => "false"
  ingress.2541437006.to_port:            "" => "22"
  ingress.3482902040.cidr_blocks.#:      "" => "1"
  ingress.3482902040.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.3482902040.from_port:          "" => "8500"
  ingress.3482902040.ipv6_cidr_blocks.#: "" => "0"
  ingress.3482902040.protocol:           "" => "tcp"
  ingress.3482902040.security_groups.#:  "" => "0"
  ingress.3482902040.self:               "" => "false"
  ingress.3482902040.to_port:            "" => "8500"
  ingress.516175195.cidr_blocks.#:       "" => "1"
  ingress.516175195.cidr_blocks.0:       "" => "0.0.0.0/0"
  ingress.516175195.from_port:           "" => "8080"
  ingress.516175195.ipv6_cidr_blocks.#:  "" => "0"
  ingress.516175195.protocol:            "" => "tcp"
  ingress.516175195.security_groups.#:   "" => "0"
  ingress.516175195.self:                "" => "false"
  ingress.516175195.to_port:             "" => "8080"
  ingress.871967094.cidr_blocks.#:       "" => "1"
  ingress.871967094.cidr_blocks.0:       "" => "0.0.0.0/0"
  ingress.871967094.from_port:           "" => "4400"
  ingress.871967094.ipv6_cidr_blocks.#:  "" => "0"
  ingress.871967094.protocol:            "" => "tcp"
  ingress.871967094.security_groups.#:   "" => "0"
  ingress.871967094.self:                "" => "false"
  ingress.871967094.to_port:             "" => "4400"
  name:                                  "" => "mantl-control"
  owner_id:                              "" => "<computed>"
  tags.%:                                "" => "1"
  tags.KubernetesCluster:                "" => "mantl"
  vpc_id:                                "" => "vpc-711d7517"
module.vpc.aws_subnet.main.0: Creation complete (ID: subnet-a4835dec)
module.vpc.aws_subnet.main.1: Creation complete (ID: subnet-18aa137e)
module.vpc.aws_subnet.main.2: Creation complete (ID: subnet-d6da998d)
module.vpc.aws_internet_gateway.main: Creation complete (ID: igw-fd773b9a)
module.vpc.aws_route_table.main: Creating...
  route.#:                                   "" => "1"
  route.129388183.cidr_block:                "" => "0.0.0.0/0"
  route.129388183.egress_only_gateway_id:    "" => ""
  route.129388183.gateway_id:                "" => "igw-fd773b9a"
  route.129388183.instance_id:               "" => ""
  route.129388183.ipv6_cidr_block:           "" => ""
  route.129388183.nat_gateway_id:            "" => ""
  route.129388183.network_interface_id:      "" => ""
  route.129388183.vpc_peering_connection_id: "" => ""
  tags.%:                                    "" => "2"
  tags.KubernetesCluster:                    "" => "mantl"
  tags.Name:                                 "" => "mantl"
  vpc_id:                                    "" => "vpc-711d7517"
module.security-groups.aws_security_group.ui: Creation complete (ID: sg-3384484e)
module.security-groups.aws_security_group.control: Creation complete (ID: sg-5b814d26)
module.vpc.aws_route_table.main: Creation complete (ID: rtb-8d7caaf4)
module.vpc.aws_main_route_table_association.main: Creating...
  original_route_table_id: "" => "<computed>"
  route_table_id:          "" => "rtb-8d7caaf4"
  vpc_id:                  "" => "vpc-711d7517"
module.vpc.aws_route_table_association.main.1: Creating...
  route_table_id: "" => "rtb-8d7caaf4"
  subnet_id:      "" => "subnet-18aa137e"
module.vpc.aws_route_table_association.main.2: Creating...
  route_table_id: "" => "rtb-8d7caaf4"
  subnet_id:      "" => "subnet-d6da998d"
module.vpc.aws_route_table_association.main.0: Creating...
  route_table_id: "" => "rtb-8d7caaf4"
  subnet_id:      "" => "subnet-a4835dec"
module.vpc.aws_route_table_association.main.1: Creation complete (ID: rtbassoc-6a3c5b12)
module.vpc.aws_route_table_association.main.2: Creation complete (ID: rtbassoc-9a3e59e2)
module.vpc.aws_route_table_association.main.0: Creation complete (ID: rtbassoc-1b3f5863)
module.vpc.aws_main_route_table_association.main: Creation complete (ID: rtbassoc-153c5b6d)
Error applying plan:

2 error(s) occurred:

* aws_key_pair.deployer: 1 error(s) occurred:

* aws_key_pair.deployer: Error import KeyPair: InvalidKeyPair.Duplicate: The keypair 'key-mantl' already exists.
	status code: 400, request id: 431faf4c-fed2-4e5e-8fe7-ce80512dba32
* module.iam-profiles.aws_iam_role.control_role: 1 error(s) occurred:

* aws_iam_role.control_role: Error creating IAM Role mantl-control-role: EntityAlreadyExists: Role with name mantl-control-role already exists.
	status code: 409, request id: 14381975-a1b6-11e7-aa1a-cf97ecad991b

Terraform does not automatically rollback in the face of errors.
Instead, your Terraform state file has been partially updated with
any resources that successfully completed. Please address the error
above and apply again to incrementally change your infrastructure.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws ec2 describe-keypairs
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help
aws: error: argument operation: Invalid choice, valid choices are:

accept-reserved-instances-exchange-quote | accept-vpc-peering-connection           
allocate-address                         | allocate-hosts                          
assign-ipv6-addresses                    | assign-private-ip-addresses             
associate-address                        | associate-dhcp-options                  
associate-iam-instance-profile           | associate-route-table                   
associate-subnet-cidr-block              | associate-vpc-cidr-block                
attach-classic-link-vpc                  | attach-internet-gateway                 
attach-network-interface                 | attach-volume                           
attach-vpn-gateway                       | authorize-security-group-egress         
authorize-security-group-ingress         | bundle-instance                         
cancel-bundle-task                       | cancel-conversion-task                  
cancel-export-task                       | cancel-import-task                      
cancel-reserved-instances-listing        | cancel-spot-fleet-requests              
cancel-spot-instance-requests            | confirm-product-instance                
copy-image                               | copy-snapshot                           
create-customer-gateway                  | create-dhcp-options                     
create-egress-only-internet-gateway      | create-flow-logs                        
create-fpga-image                        | create-image                            
create-instance-export-task              | create-internet-gateway                 
create-key-pair                          | create-nat-gateway                      
create-network-acl                       | create-network-acl-entry                
create-network-interface                 | create-network-interface-permission     
create-placement-group                   | create-reserved-instances-listing       
create-route                             | create-route-table                      
create-security-group                    | create-snapshot                         
create-spot-datafeed-subscription        | create-subnet                           
create-tags                              | create-volume                           
create-vpc                               | create-vpc-endpoint                     
create-vpc-peering-connection            | create-vpn-connection                   
create-vpn-connection-route              | create-vpn-gateway                      
delete-customer-gateway                  | delete-dhcp-options                     
delete-egress-only-internet-gateway      | delete-flow-logs                        
delete-internet-gateway                  | delete-key-pair                         
delete-nat-gateway                       | delete-network-acl                      
delete-network-acl-entry                 | delete-network-interface                
delete-network-interface-permission      | delete-placement-group                  
delete-route                             | delete-route-table                      
delete-security-group                    | delete-snapshot                         
delete-spot-datafeed-subscription        | delete-subnet                           
delete-tags                              | delete-volume                           
delete-vpc                               | delete-vpc-endpoints                    
delete-vpc-peering-connection            | delete-vpn-connection                   
delete-vpn-connection-route              | delete-vpn-gateway                      
deregister-image                         | describe-account-attributes             
describe-addresses                       | describe-availability-zones             
describe-bundle-tasks                    | describe-classic-link-instances         
describe-conversion-tasks                | describe-customer-gateways              
describe-dhcp-options                    | describe-egress-only-internet-gateways  
describe-export-tasks                    | describe-flow-logs                      
describe-fpga-images                     | describe-host-reservation-offerings     
describe-host-reservations               | describe-hosts                          
describe-iam-instance-profile-associations | describe-id-format                      
describe-identity-id-format              | describe-image-attribute                
describe-images                          | describe-import-image-tasks             
describe-import-snapshot-tasks           | describe-instance-attribute             
describe-instance-status                 | describe-instances                      
describe-internet-gateways               | describe-key-pairs                      
describe-moving-addresses                | describe-nat-gateways                   
describe-network-acls                    | describe-network-interface-attribute    
describe-network-interface-permissions   | describe-network-interfaces             
describe-placement-groups                | describe-prefix-lists                   
describe-regions                         | describe-reserved-instances             
describe-reserved-instances-listings     | describe-reserved-instances-modifications
describe-reserved-instances-offerings    | describe-route-tables                   
describe-scheduled-instance-availability | describe-scheduled-instances            
describe-security-group-references       | describe-security-groups                
describe-snapshot-attribute              | describe-snapshots                      
describe-spot-datafeed-subscription      | describe-spot-fleet-instances           
describe-spot-fleet-request-history      | describe-spot-fleet-requests            
describe-spot-instance-requests          | describe-spot-price-history             
describe-stale-security-groups           | describe-subnets                        
describe-tags                            | describe-volume-attribute               
describe-volume-status                   | describe-volumes                        
describe-volumes-modifications           | describe-vpc-attribute                  
describe-vpc-classic-link                | describe-vpc-classic-link-dns-support   
describe-vpc-endpoint-services           | describe-vpc-endpoints                  
describe-vpc-peering-connections         | describe-vpcs                           
describe-vpn-connections                 | describe-vpn-gateways                   
detach-classic-link-vpc                  | detach-internet-gateway                 
detach-network-interface                 | detach-volume                           
detach-vpn-gateway                       | disable-vgw-route-propagation           
disable-vpc-classic-link                 | disable-vpc-classic-link-dns-support    
disassociate-address                     | disassociate-iam-instance-profile       
disassociate-route-table                 | disassociate-subnet-cidr-block          
disassociate-vpc-cidr-block              | enable-vgw-route-propagation            
enable-volume-io                         | enable-vpc-classic-link                 
enable-vpc-classic-link-dns-support      | get-console-output                      
get-console-screenshot                   | get-host-reservation-purchase-preview   
get-password-data                        | get-reserved-instances-exchange-quote   
import-image                             | import-key-pair                         
import-snapshot                          | modify-hosts                            
modify-id-format                         | modify-identity-id-format               
modify-image-attribute                   | modify-instance-attribute               
modify-instance-placement                | modify-network-interface-attribute      
modify-reserved-instances                | modify-snapshot-attribute               
modify-spot-fleet-request                | modify-subnet-attribute                 
modify-volume                            | modify-volume-attribute                 
modify-vpc-attribute                     | modify-vpc-endpoint                     
modify-vpc-peering-connection-options    | monitor-instances                       
move-address-to-vpc                      | purchase-host-reservation               
purchase-reserved-instances-offering     | purchase-scheduled-instances            
reboot-instances                         | register-image                          
reject-vpc-peering-connection            | release-address                         
release-hosts                            | replace-iam-instance-profile-association
replace-network-acl-association          | replace-network-acl-entry               
replace-route                            | replace-route-table-association         
report-instance-status                   | request-spot-fleet                      
request-spot-instances                   | reset-image-attribute                   
reset-instance-attribute                 | reset-network-interface-attribute       
reset-snapshot-attribute                 | restore-address-to-classic              
revoke-security-group-egress             | revoke-security-group-ingress           
run-instances                            | run-scheduled-instances                 
start-instances                          | stop-instances                          
terminate-instances                      | unassign-ipv6-addresses                 
unassign-private-ip-addresses            | unmonitor-instances                     
wait                                     | help                                    


Invalid choice: 'describe-keypairs', maybe you meant:

  * describe-key-pairs
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws ec2 describe-key-pairs
{
    "KeyPairs": [
        {
            "KeyName": "aws01", 
            "KeyFingerprint": "7a:51:71:94:b1:6d:c7:19:a5:67:cc:6d:89:29:52:2a"
        }, 
        {
            "KeyName": "HQwestkey", 
            "KeyFingerprint": "a5:9b:8f:c7:98:de:b0:5b:35:7a:85:33:80:69:b9:fd"
        }, 
        {
            "KeyName": "key-mantl", 
            "KeyFingerprint": "39:89:b4:e6:4c:71:7f:a1:21:90:70:08:6b:65:3e:cd"
        }
    ]
}
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws ec2 delete-key-pairs key-mantl
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help
aws: error: argument operation: Invalid choice, valid choices are:

accept-reserved-instances-exchange-quote | accept-vpc-peering-connection           
allocate-address                         | allocate-hosts                          
assign-ipv6-addresses                    | assign-private-ip-addresses             
associate-address                        | associate-dhcp-options                  
associate-iam-instance-profile           | associate-route-table                   
associate-subnet-cidr-block              | associate-vpc-cidr-block                
attach-classic-link-vpc                  | attach-internet-gateway                 
attach-network-interface                 | attach-volume                           
attach-vpn-gateway                       | authorize-security-group-egress         
authorize-security-group-ingress         | bundle-instance                         
cancel-bundle-task                       | cancel-conversion-task                  
cancel-export-task                       | cancel-import-task                      
cancel-reserved-instances-listing        | cancel-spot-fleet-requests              
cancel-spot-instance-requests            | confirm-product-instance                
copy-image                               | copy-snapshot                           
create-customer-gateway                  | create-dhcp-options                     
create-egress-only-internet-gateway      | create-flow-logs                        
create-fpga-image                        | create-image                            
create-instance-export-task              | create-internet-gateway                 
create-key-pair                          | create-nat-gateway                      
create-network-acl                       | create-network-acl-entry                
create-network-interface                 | create-network-interface-permission     
create-placement-group                   | create-reserved-instances-listing       
create-route                             | create-route-table                      
create-security-group                    | create-snapshot                         
create-spot-datafeed-subscription        | create-subnet                           
create-tags                              | create-volume                           
create-vpc                               | create-vpc-endpoint                     
create-vpc-peering-connection            | create-vpn-connection                   
create-vpn-connection-route              | create-vpn-gateway                      
delete-customer-gateway                  | delete-dhcp-options                     
delete-egress-only-internet-gateway      | delete-flow-logs                        
delete-internet-gateway                  | delete-key-pair                         
delete-nat-gateway                       | delete-network-acl                      
delete-network-acl-entry                 | delete-network-interface                
delete-network-interface-permission      | delete-placement-group                  
delete-route                             | delete-route-table                      
delete-security-group                    | delete-snapshot                         
delete-spot-datafeed-subscription        | delete-subnet                           
delete-tags                              | delete-volume                           
delete-vpc                               | delete-vpc-endpoints                    
delete-vpc-peering-connection            | delete-vpn-connection                   
delete-vpn-connection-route              | delete-vpn-gateway                      
deregister-image                         | describe-account-attributes             
describe-addresses                       | describe-availability-zones             
describe-bundle-tasks                    | describe-classic-link-instances         
describe-conversion-tasks                | describe-customer-gateways              
describe-dhcp-options                    | describe-egress-only-internet-gateways  
describe-export-tasks                    | describe-flow-logs                      
describe-fpga-images                     | describe-host-reservation-offerings     
describe-host-reservations               | describe-hosts                          
describe-iam-instance-profile-associations | describe-id-format                      
describe-identity-id-format              | describe-image-attribute                
describe-images                          | describe-import-image-tasks             
describe-import-snapshot-tasks           | describe-instance-attribute             
describe-instance-status                 | describe-instances                      
describe-internet-gateways               | describe-key-pairs                      
describe-moving-addresses                | describe-nat-gateways                   
describe-network-acls                    | describe-network-interface-attribute    
describe-network-interface-permissions   | describe-network-interfaces             
describe-placement-groups                | describe-prefix-lists                   
describe-regions                         | describe-reserved-instances             
describe-reserved-instances-listings     | describe-reserved-instances-modifications
describe-reserved-instances-offerings    | describe-route-tables                   
describe-scheduled-instance-availability | describe-scheduled-instances            
describe-security-group-references       | describe-security-groups                
describe-snapshot-attribute              | describe-snapshots                      
describe-spot-datafeed-subscription      | describe-spot-fleet-instances           
describe-spot-fleet-request-history      | describe-spot-fleet-requests            
describe-spot-instance-requests          | describe-spot-price-history             
describe-stale-security-groups           | describe-subnets                        
describe-tags                            | describe-volume-attribute               
describe-volume-status                   | describe-volumes                        
describe-volumes-modifications           | describe-vpc-attribute                  
describe-vpc-classic-link                | describe-vpc-classic-link-dns-support   
describe-vpc-endpoint-services           | describe-vpc-endpoints                  
describe-vpc-peering-connections         | describe-vpcs                           
describe-vpn-connections                 | describe-vpn-gateways                   
detach-classic-link-vpc                  | detach-internet-gateway                 
detach-network-interface                 | detach-volume                           
detach-vpn-gateway                       | disable-vgw-route-propagation           
disable-vpc-classic-link                 | disable-vpc-classic-link-dns-support    
disassociate-address                     | disassociate-iam-instance-profile       
disassociate-route-table                 | disassociate-subnet-cidr-block          
disassociate-vpc-cidr-block              | enable-vgw-route-propagation            
enable-volume-io                         | enable-vpc-classic-link                 
enable-vpc-classic-link-dns-support      | get-console-output                      
get-console-screenshot                   | get-host-reservation-purchase-preview   
get-password-data                        | get-reserved-instances-exchange-quote   
import-image                             | import-key-pair                         
import-snapshot                          | modify-hosts                            
modify-id-format                         | modify-identity-id-format               
modify-image-attribute                   | modify-instance-attribute               
modify-instance-placement                | modify-network-interface-attribute      
modify-reserved-instances                | modify-snapshot-attribute               
modify-spot-fleet-request                | modify-subnet-attribute                 
modify-volume                            | modify-volume-attribute                 
modify-vpc-attribute                     | modify-vpc-endpoint                     
modify-vpc-peering-connection-options    | monitor-instances                       
move-address-to-vpc                      | purchase-host-reservation               
purchase-reserved-instances-offering     | purchase-scheduled-instances            
reboot-instances                         | register-image                          
reject-vpc-peering-connection            | release-address                         
release-hosts                            | replace-iam-instance-profile-association
replace-network-acl-association          | replace-network-acl-entry               
replace-route                            | replace-route-table-association         
report-instance-status                   | request-spot-fleet                      
request-spot-instances                   | reset-image-attribute                   
reset-instance-attribute                 | reset-network-interface-attribute       
reset-snapshot-attribute                 | restore-address-to-classic              
revoke-security-group-egress             | revoke-security-group-ingress           
run-instances                            | run-scheduled-instances                 
start-instances                          | stop-instances                          
terminate-instances                      | unassign-ipv6-addresses                 
unassign-private-ip-addresses            | unmonitor-instances                     
wait                                     | help                                    


Invalid choice: 'delete-key-pairs', maybe you meant:

  * delete-key-pair
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws ec2 delete-key-pair key-mantl
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help
aws: error: argument --key-name is required
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws ec2 delete-key-pair --key-name key-mantl
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform apply
aws_vpc.main: Refreshing state... (ID: vpc-711d7517)
aws_subnet.main.2: Refreshing state... (ID: subnet-d6da998d)
aws_subnet.main.0: Refreshing state... (ID: subnet-a4835dec)
aws_subnet.main.1: Refreshing state... (ID: subnet-18aa137e)
aws_internet_gateway.main: Refreshing state... (ID: igw-fd773b9a)
aws_security_group.control: Refreshing state... (ID: sg-5b814d26)
aws_security_group.ui: Refreshing state... (ID: sg-3384484e)
aws_route_table.main: Refreshing state... (ID: rtb-8d7caaf4)
aws_main_route_table_association.main: Refreshing state... (ID: rtbassoc-153c5b6d)
aws_route_table_association.main.0: Refreshing state... (ID: rtbassoc-1b3f5863)
aws_route_table_association.main.1: Refreshing state... (ID: rtbassoc-6a3c5b12)
aws_route_table_association.main.2: Refreshing state... (ID: rtbassoc-9a3e59e2)
aws_key_pair.deployer: Creating...
  fingerprint: "" => "<computed>"
  key_name:    "" => "key-mantl"
  public_key:  "" => "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDh/pa8IkN1vfFIIgjYoD0pTd7QQvzNpG9aI80xGdX+CukGiHl1tFDDDz8atE/3pT25zGhXqlryl2yB54iknP48eiIpg8Pgn5zrNNbeJqBhIFmpuLIMPKpgnSSnYUoqGeCGiTWwEnQM2DRJt8RDvQch6Akw3+XiUhc4PlYDGzU4CptuDLz03PJGg85tEQA+4Kthr5mu16rtr0jg1VumLhs67d54ZVPI0HnK5Nc3a4qXvEtqPwYq7ecaPE7AqWb/UJshakKp05OjL6JXExAviIZ8Tro2GJMj3hfQA4rdnWSQ599lwm/crJXG5fLfdxVTkyQVQCGq/c3FKvpXtR5eL26p hongqizhang@hongqis-MacBook-Pro.local"
aws_key_pair.deployer: Creation complete (ID: key-mantl)
module.iam-profiles.aws_iam_role.control_role: Creating...
  arn:                "" => "<computed>"
  assume_role_policy: "" => "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Principal\": { \"Service\": \"ec2.amazonaws.com\"},\n      \"Action\": \"sts:AssumeRole\"\n    }\n  ]\n}\n"
  create_date:        "" => "<computed>"
  name:               "" => "mantl-control-role"
  path:               "" => "/"
  unique_id:          "" => "<computed>"
Error applying plan:

1 error(s) occurred:

* module.iam-profiles.aws_iam_role.control_role: 1 error(s) occurred:

* aws_iam_role.control_role: Error creating IAM Role mantl-control-role: EntityAlreadyExists: Role with name mantl-control-role already exists.
	status code: 409, request id: 66e71725-a1b6-11e7-816d-43092c402102

Terraform does not automatically rollback in the face of errors.
Instead, your Terraform state file has been partially updated with
any resources that successfully completed. Please address the error
above and apply again to incrementally change your infrastructure.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws ec2 desscribe-IAM-roles
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help
aws: error: argument operation: Invalid choice, valid choices are:

accept-reserved-instances-exchange-quote | accept-vpc-peering-connection           
allocate-address                         | allocate-hosts                          
assign-ipv6-addresses                    | assign-private-ip-addresses             
associate-address                        | associate-dhcp-options                  
associate-iam-instance-profile           | associate-route-table                   
associate-subnet-cidr-block              | associate-vpc-cidr-block                
attach-classic-link-vpc                  | attach-internet-gateway                 
attach-network-interface                 | attach-volume                           
attach-vpn-gateway                       | authorize-security-group-egress         
authorize-security-group-ingress         | bundle-instance                         
cancel-bundle-task                       | cancel-conversion-task                  
cancel-export-task                       | cancel-import-task                      
cancel-reserved-instances-listing        | cancel-spot-fleet-requests              
cancel-spot-instance-requests            | confirm-product-instance                
copy-image                               | copy-snapshot                           
create-customer-gateway                  | create-dhcp-options                     
create-egress-only-internet-gateway      | create-flow-logs                        
create-fpga-image                        | create-image                            
create-instance-export-task              | create-internet-gateway                 
create-key-pair                          | create-nat-gateway                      
create-network-acl                       | create-network-acl-entry                
create-network-interface                 | create-network-interface-permission     
create-placement-group                   | create-reserved-instances-listing       
create-route                             | create-route-table                      
create-security-group                    | create-snapshot                         
create-spot-datafeed-subscription        | create-subnet                           
create-tags                              | create-volume                           
create-vpc                               | create-vpc-endpoint                     
create-vpc-peering-connection            | create-vpn-connection                   
create-vpn-connection-route              | create-vpn-gateway                      
delete-customer-gateway                  | delete-dhcp-options                     
delete-egress-only-internet-gateway      | delete-flow-logs                        
delete-internet-gateway                  | delete-key-pair                         
delete-nat-gateway                       | delete-network-acl                      
delete-network-acl-entry                 | delete-network-interface                
delete-network-interface-permission      | delete-placement-group                  
delete-route                             | delete-route-table                      
delete-security-group                    | delete-snapshot                         
delete-spot-datafeed-subscription        | delete-subnet                           
delete-tags                              | delete-volume                           
delete-vpc                               | delete-vpc-endpoints                    
delete-vpc-peering-connection            | delete-vpn-connection                   
delete-vpn-connection-route              | delete-vpn-gateway                      
deregister-image                         | describe-account-attributes             
describe-addresses                       | describe-availability-zones             
describe-bundle-tasks                    | describe-classic-link-instances         
describe-conversion-tasks                | describe-customer-gateways              
describe-dhcp-options                    | describe-egress-only-internet-gateways  
describe-export-tasks                    | describe-flow-logs                      
describe-fpga-images                     | describe-host-reservation-offerings     
describe-host-reservations               | describe-hosts                          
describe-iam-instance-profile-associations | describe-id-format                      
describe-identity-id-format              | describe-image-attribute                
describe-images                          | describe-import-image-tasks             
describe-import-snapshot-tasks           | describe-instance-attribute             
describe-instance-status                 | describe-instances                      
describe-internet-gateways               | describe-key-pairs                      
describe-moving-addresses                | describe-nat-gateways                   
describe-network-acls                    | describe-network-interface-attribute    
describe-network-interface-permissions   | describe-network-interfaces             
describe-placement-groups                | describe-prefix-lists                   
describe-regions                         | describe-reserved-instances             
describe-reserved-instances-listings     | describe-reserved-instances-modifications
describe-reserved-instances-offerings    | describe-route-tables                   
describe-scheduled-instance-availability | describe-scheduled-instances            
describe-security-group-references       | describe-security-groups                
describe-snapshot-attribute              | describe-snapshots                      
describe-spot-datafeed-subscription      | describe-spot-fleet-instances           
describe-spot-fleet-request-history      | describe-spot-fleet-requests            
describe-spot-instance-requests          | describe-spot-price-history             
describe-stale-security-groups           | describe-subnets                        
describe-tags                            | describe-volume-attribute               
describe-volume-status                   | describe-volumes                        
describe-volumes-modifications           | describe-vpc-attribute                  
describe-vpc-classic-link                | describe-vpc-classic-link-dns-support   
describe-vpc-endpoint-services           | describe-vpc-endpoints                  
describe-vpc-peering-connections         | describe-vpcs                           
describe-vpn-connections                 | describe-vpn-gateways                   
detach-classic-link-vpc                  | detach-internet-gateway                 
detach-network-interface                 | detach-volume                           
detach-vpn-gateway                       | disable-vgw-route-propagation           
disable-vpc-classic-link                 | disable-vpc-classic-link-dns-support    
disassociate-address                     | disassociate-iam-instance-profile       
disassociate-route-table                 | disassociate-subnet-cidr-block          
disassociate-vpc-cidr-block              | enable-vgw-route-propagation            
enable-volume-io                         | enable-vpc-classic-link                 
enable-vpc-classic-link-dns-support      | get-console-output                      
get-console-screenshot                   | get-host-reservation-purchase-preview   
get-password-data                        | get-reserved-instances-exchange-quote   
import-image                             | import-key-pair                         
import-snapshot                          | modify-hosts                            
modify-id-format                         | modify-identity-id-format               
modify-image-attribute                   | modify-instance-attribute               
modify-instance-placement                | modify-network-interface-attribute      
modify-reserved-instances                | modify-snapshot-attribute               
modify-spot-fleet-request                | modify-subnet-attribute                 
modify-volume                            | modify-volume-attribute                 
modify-vpc-attribute                     | modify-vpc-endpoint                     
modify-vpc-peering-connection-options    | monitor-instances                       
move-address-to-vpc                      | purchase-host-reservation               
purchase-reserved-instances-offering     | purchase-scheduled-instances            
reboot-instances                         | register-image                          
reject-vpc-peering-connection            | release-address                         
release-hosts                            | replace-iam-instance-profile-association
replace-network-acl-association          | replace-network-acl-entry               
replace-route                            | replace-route-table-association         
report-instance-status                   | request-spot-fleet                      
request-spot-instances                   | reset-image-attribute                   
reset-instance-attribute                 | reset-network-interface-attribute       
reset-snapshot-attribute                 | restore-address-to-classic              
revoke-security-group-egress             | revoke-security-group-ingress           
run-instances                            | run-scheduled-instances                 
start-instances                          | stop-instances                          
terminate-instances                      | unassign-ipv6-addresses                 
unassign-private-ip-addresses            | unmonitor-instances                     
wait                                     | help                                    
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform apply
aws_key_pair.deployer: Refreshing state... (ID: key-mantl)
aws_vpc.main: Refreshing state... (ID: vpc-711d7517)
aws_internet_gateway.main: Refreshing state... (ID: igw-fd773b9a)
aws_subnet.main.2: Refreshing state... (ID: subnet-d6da998d)
aws_subnet.main.0: Refreshing state... (ID: subnet-a4835dec)
aws_subnet.main.1: Refreshing state... (ID: subnet-18aa137e)
aws_security_group.control: Refreshing state... (ID: sg-5b814d26)
aws_security_group.ui: Refreshing state... (ID: sg-3384484e)
aws_route_table.main: Refreshing state... (ID: rtb-8d7caaf4)
aws_main_route_table_association.main: Refreshing state... (ID: rtbassoc-153c5b6d)
aws_route_table_association.main.2: Refreshing state... (ID: rtbassoc-9a3e59e2)
aws_route_table_association.main.0: Refreshing state... (ID: rtbassoc-1b3f5863)
aws_route_table_association.main.1: Refreshing state... (ID: rtbassoc-6a3c5b12)
module.iam-profiles.aws_iam_role.control_role: Creating...
  arn:                "" => "<computed>"
  assume_role_policy: "" => "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Principal\": { \"Service\": \"ec2.amazonaws.com\"},\n      \"Action\": \"sts:AssumeRole\"\n    }\n  ]\n}\n"
  create_date:        "" => "<computed>"
  name:               "" => "mantl-control-role"
  path:               "" => "/"
  unique_id:          "" => "<computed>"
Error applying plan:

1 error(s) occurred:

* module.iam-profiles.aws_iam_role.control_role: 1 error(s) occurred:

* aws_iam_role.control_role: Error creating IAM Role mantl-control-role: EntityAlreadyExists: Role with name mantl-control-role already exists.
	status code: 409, request id: a262c118-a1b6-11e7-aba2-0d01ce53d301

Terraform does not automatically rollback in the face of errors.
Instead, your Terraform state file has been partially updated with
any resources that successfully completed. Please address the error
above and apply again to incrementally change your infrastructure.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws ec2 describe-roles
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help
aws: error: argument operation: Invalid choice, valid choices are:

accept-reserved-instances-exchange-quote | accept-vpc-peering-connection           
allocate-address                         | allocate-hosts                          
assign-ipv6-addresses                    | assign-private-ip-addresses             
associate-address                        | associate-dhcp-options                  
associate-iam-instance-profile           | associate-route-table                   
associate-subnet-cidr-block              | associate-vpc-cidr-block                
attach-classic-link-vpc                  | attach-internet-gateway                 
attach-network-interface                 | attach-volume                           
attach-vpn-gateway                       | authorize-security-group-egress         
authorize-security-group-ingress         | bundle-instance                         
cancel-bundle-task                       | cancel-conversion-task                  
cancel-export-task                       | cancel-import-task                      
cancel-reserved-instances-listing        | cancel-spot-fleet-requests              
cancel-spot-instance-requests            | confirm-product-instance                
copy-image                               | copy-snapshot                           
create-customer-gateway                  | create-dhcp-options                     
create-egress-only-internet-gateway      | create-flow-logs                        
create-fpga-image                        | create-image                            
create-instance-export-task              | create-internet-gateway                 
create-key-pair                          | create-nat-gateway                      
create-network-acl                       | create-network-acl-entry                
create-network-interface                 | create-network-interface-permission     
create-placement-group                   | create-reserved-instances-listing       
create-route                             | create-route-table                      
create-security-group                    | create-snapshot                         
create-spot-datafeed-subscription        | create-subnet                           
create-tags                              | create-volume                           
create-vpc                               | create-vpc-endpoint                     
create-vpc-peering-connection            | create-vpn-connection                   
create-vpn-connection-route              | create-vpn-gateway                      
delete-customer-gateway                  | delete-dhcp-options                     
delete-egress-only-internet-gateway      | delete-flow-logs                        
delete-internet-gateway                  | delete-key-pair                         
delete-nat-gateway                       | delete-network-acl                      
delete-network-acl-entry                 | delete-network-interface                
delete-network-interface-permission      | delete-placement-group                  
delete-route                             | delete-route-table                      
delete-security-group                    | delete-snapshot                         
delete-spot-datafeed-subscription        | delete-subnet                           
delete-tags                              | delete-volume                           
delete-vpc                               | delete-vpc-endpoints                    
delete-vpc-peering-connection            | delete-vpn-connection                   
delete-vpn-connection-route              | delete-vpn-gateway                      
deregister-image                         | describe-account-attributes             
describe-addresses                       | describe-availability-zones             
describe-bundle-tasks                    | describe-classic-link-instances         
describe-conversion-tasks                | describe-customer-gateways              
describe-dhcp-options                    | describe-egress-only-internet-gateways  
describe-export-tasks                    | describe-flow-logs                      
describe-fpga-images                     | describe-host-reservation-offerings     
describe-host-reservations               | describe-hosts                          
describe-iam-instance-profile-associations | describe-id-format                      
describe-identity-id-format              | describe-image-attribute                
describe-images                          | describe-import-image-tasks             
describe-import-snapshot-tasks           | describe-instance-attribute             
describe-instance-status                 | describe-instances                      
describe-internet-gateways               | describe-key-pairs                      
describe-moving-addresses                | describe-nat-gateways                   
describe-network-acls                    | describe-network-interface-attribute    
describe-network-interface-permissions   | describe-network-interfaces             
describe-placement-groups                | describe-prefix-lists                   
describe-regions                         | describe-reserved-instances             
describe-reserved-instances-listings     | describe-reserved-instances-modifications
describe-reserved-instances-offerings    | describe-route-tables                   
describe-scheduled-instance-availability | describe-scheduled-instances            
describe-security-group-references       | describe-security-groups                
describe-snapshot-attribute              | describe-snapshots                      
describe-spot-datafeed-subscription      | describe-spot-fleet-instances           
describe-spot-fleet-request-history      | describe-spot-fleet-requests            
describe-spot-instance-requests          | describe-spot-price-history             
describe-stale-security-groups           | describe-subnets                        
describe-tags                            | describe-volume-attribute               
describe-volume-status                   | describe-volumes                        
describe-volumes-modifications           | describe-vpc-attribute                  
describe-vpc-classic-link                | describe-vpc-classic-link-dns-support   
describe-vpc-endpoint-services           | describe-vpc-endpoints                  
describe-vpc-peering-connections         | describe-vpcs                           
describe-vpn-connections                 | describe-vpn-gateways                   
detach-classic-link-vpc                  | detach-internet-gateway                 
detach-network-interface                 | detach-volume                           
detach-vpn-gateway                       | disable-vgw-route-propagation           
disable-vpc-classic-link                 | disable-vpc-classic-link-dns-support    
disassociate-address                     | disassociate-iam-instance-profile       
disassociate-route-table                 | disassociate-subnet-cidr-block          
disassociate-vpc-cidr-block              | enable-vgw-route-propagation            
enable-volume-io                         | enable-vpc-classic-link                 
enable-vpc-classic-link-dns-support      | get-console-output                      
get-console-screenshot                   | get-host-reservation-purchase-preview   
get-password-data                        | get-reserved-instances-exchange-quote   
import-image                             | import-key-pair                         
import-snapshot                          | modify-hosts                            
modify-id-format                         | modify-identity-id-format               
modify-image-attribute                   | modify-instance-attribute               
modify-instance-placement                | modify-network-interface-attribute      
modify-reserved-instances                | modify-snapshot-attribute               
modify-spot-fleet-request                | modify-subnet-attribute                 
modify-volume                            | modify-volume-attribute                 
modify-vpc-attribute                     | modify-vpc-endpoint                     
modify-vpc-peering-connection-options    | monitor-instances                       
move-address-to-vpc                      | purchase-host-reservation               
purchase-reserved-instances-offering     | purchase-scheduled-instances            
reboot-instances                         | register-image                          
reject-vpc-peering-connection            | release-address                         
release-hosts                            | replace-iam-instance-profile-association
replace-network-acl-association          | replace-network-acl-entry               
replace-route                            | replace-route-table-association         
report-instance-status                   | request-spot-fleet                      
request-spot-instances                   | reset-image-attribute                   
reset-instance-attribute                 | reset-network-interface-attribute       
reset-snapshot-attribute                 | restore-address-to-classic              
revoke-security-group-egress             | revoke-security-group-ingress           
run-instances                            | run-scheduled-instances                 
start-instances                          | stop-instances                          
terminate-instances                      | unassign-ipv6-addresses                 
unassign-private-ip-addresses            | unmonitor-instances                     
wait                                     | help                                    


Invalid choice: 'describe-roles', maybe you meant:

  * describe-volumes
  * describe-route-tables
  * describe-regions
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws ec2 help|grep role
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform apply
aws_key_pair.deployer: Refreshing state... (ID: key-mantl)
aws_vpc.main: Refreshing state... (ID: vpc-711d7517)
aws_internet_gateway.main: Refreshing state... (ID: igw-fd773b9a)
aws_subnet.main.0: Refreshing state... (ID: subnet-a4835dec)
aws_subnet.main.2: Refreshing state... (ID: subnet-d6da998d)
aws_subnet.main.1: Refreshing state... (ID: subnet-18aa137e)
aws_security_group.ui: Refreshing state... (ID: sg-3384484e)
aws_security_group.control: Refreshing state... (ID: sg-5b814d26)
aws_route_table.main: Refreshing state... (ID: rtb-8d7caaf4)
aws_main_route_table_association.main: Refreshing state... (ID: rtbassoc-153c5b6d)
aws_route_table_association.main.2: Refreshing state... (ID: rtbassoc-9a3e59e2)
aws_route_table_association.main.0: Refreshing state... (ID: rtbassoc-1b3f5863)
aws_route_table_association.main.1: Refreshing state... (ID: rtbassoc-6a3c5b12)
module.iam-profiles.aws_iam_role.control_role: Creating...
  arn:                "" => "<computed>"
  assume_role_policy: "" => "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Principal\": { \"Service\": \"ec2.amazonaws.com\"},\n      \"Action\": \"sts:AssumeRole\"\n    }\n  ]\n}\n"
  create_date:        "" => "<computed>"
  name:               "" => "mantl-control-role"
  path:               "" => "/"
  unique_id:          "" => "<computed>"
Error applying plan:

1 error(s) occurred:

* module.iam-profiles.aws_iam_role.control_role: 1 error(s) occurred:

* aws_iam_role.control_role: Error creating IAM Role mantl-control-role: EntityAlreadyExists: Role with name mantl-control-role already exists.
	status code: 409, request id: ccf1addc-a1b6-11e7-aa1a-cf97ecad991b

Terraform does not automatically rollback in the face of errors.
Instead, your Terraform state file has been partially updated with
any resources that successfully completed. Please address the error
above and apply again to incrementally change your infrastructure.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws iam list-roles
{
    "Roles": [
        {
            "AssumeRolePolicyDocument": {
                "Version": "2012-10-17", 
                "Statement": [
                    {
                        "Action": "sts:AssumeRole", 
                        "Effect": "Allow", 
                        "Principal": {
                            "Service": "ec2.amazonaws.com"
                        }
                    }
                ]
            }, 
            "RoleId": "AROAJOHB3H5SPPUFYTONY", 
            "CreateDate": "2017-09-25T04:32:08Z", 
            "RoleName": "mantl-control-role", 
            "Path": "/", 
            "Arn": "arn:aws:iam::186454388355:role/mantl-control-role"
        }
    ]
}
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws iam delete-role mantl-control-role
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help
aws: error: argument --role-name is required
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws iam delete-role --role-name mantl-control-role

An error occurred (DeleteConflict) when calling the DeleteRole operation: Cannot delete entity, must remove roles from instance profile first.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws iam list-instance-profiles
{
    "InstanceProfiles": [
        {
            "InstanceProfileId": "AIPAI2IWUAEHBVSNRCA6Q", 
            "Roles": [
                {
                    "AssumeRolePolicyDocument": {
                        "Version": "2012-10-17", 
                        "Statement": [
                            {
                                "Action": "sts:AssumeRole", 
                                "Effect": "Allow", 
                                "Principal": {
                                    "Service": "ec2.amazonaws.com"
                                }
                            }
                        ]
                    }, 
                    "RoleId": "AROAJOHB3H5SPPUFYTONY", 
                    "CreateDate": "2017-09-25T04:32:08Z", 
                    "RoleName": "mantl-control-role", 
                    "Path": "/", 
                    "Arn": "arn:aws:iam::186454388355:role/mantl-control-role"
                }
            ], 
            "CreateDate": "2017-09-25T04:32:09Z", 
            "InstanceProfileName": "mantl-control-profile", 
            "Path": "/", 
            "Arn": "arn:aws:iam::186454388355:instance-profile/mantl-control-profile"
        }
    ]
}
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws iam delete-instance-profile aws iam list-instance-profilesaws mantl-control-profile
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help
aws: error: argument --instance-profile-name is required
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws iam delete-instance-profile aws iam list-instance-profilesaws --instance-profile-name mantl-control-profile
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help

Unknown options: iam, list-instance-profilesaws, aws
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws iam delete-instance-profile aws iam delete-instance-profile --instance-profile-name mantl-control-profile
usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help

Unknown options: iam, delete-instance-profile, aws
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws iam delete-instance-profile --instance-profile-name mantl-control-profile

An error occurred (DeleteConflict) when calling the DeleteInstanceProfile operation: Cannot delete entity, must remove roles from instance profile first.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform apply
aws_key_pair.deployer: Refreshing state... (ID: key-mantl)
aws_vpc.main: Refreshing state... (ID: vpc-711d7517)
aws_internet_gateway.main: Refreshing state... (ID: igw-fd773b9a)
aws_subnet.main.2: Refreshing state... (ID: subnet-d6da998d)
aws_subnet.main.0: Refreshing state... (ID: subnet-a4835dec)
aws_subnet.main.1: Refreshing state... (ID: subnet-18aa137e)
aws_security_group.ui: Refreshing state... (ID: sg-3384484e)
aws_security_group.control: Refreshing state... (ID: sg-5b814d26)
aws_route_table.main: Refreshing state... (ID: rtb-8d7caaf4)
aws_main_route_table_association.main: Refreshing state... (ID: rtbassoc-153c5b6d)
aws_route_table_association.main.2: Refreshing state... (ID: rtbassoc-9a3e59e2)
aws_route_table_association.main.0: Refreshing state... (ID: rtbassoc-1b3f5863)
aws_route_table_association.main.1: Refreshing state... (ID: rtbassoc-6a3c5b12)
module.iam-profiles.aws_iam_role.control_role: Creating...
  arn:                "" => "<computed>"
  assume_role_policy: "" => "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Principal\": { \"Service\": \"ec2.amazonaws.com\"},\n      \"Action\": \"sts:AssumeRole\"\n    }\n  ]\n}\n"
  create_date:        "" => "<computed>"
  name:               "" => "mantl-control-role"
  path:               "" => "/"
  unique_id:          "" => "<computed>"
module.iam-profiles.aws_iam_role.control_role: Creation complete (ID: mantl-control-role)
module.iam-profiles.aws_iam_role_policy.control_policy: Creating...
  name:   "" => "mantl-control-policy"
  policy: "" => "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"ec2:*\"],\n      \"Resource\": [\"*\"]\n    },\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"elasticloadbalancing:*\"],\n      \"Resource\": [\"*\"]\n    },\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"route53:*\"],\n      \"Resource\": [\"*\"]\n    }\n  ]\n}\n"
  role:   "" => "mantl-control-role"
module.iam-profiles.aws_iam_instance_profile.control_profile: Creating...
  arn:         "" => "<computed>"
  create_date: "" => "<computed>"
  name:        "" => "mantl-control-profile"
  path:        "" => "/"
  role:        "" => "mantl-control-role"
  roles.#:     "" => "<computed>"
  unique_id:   "" => "<computed>"
module.iam-profiles.aws_iam_role_policy.control_policy: Creation complete (ID: mantl-control-role:mantl-control-policy)
Error applying plan:

1 error(s) occurred:

* module.iam-profiles.aws_iam_instance_profile.control_profile: 1 error(s) occurred:

* aws_iam_instance_profile.control_profile: Error creating IAM instance profile mantl-control-profile: EntityAlreadyExists: Instance Profile mantl-control-profile already exists.
	status code: 409, request id: 09d61a1c-a1b8-11e7-816d-43092c402102

Terraform does not automatically rollback in the face of errors.
Instead, your Terraform state file has been partially updated with
any resources that successfully completed. Please address the error
above and apply again to incrementally change your infrastructure.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ aws iam delete-instance-profile --instance-profile-name mantl-control-profile
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform apply
aws_key_pair.deployer: Refreshing state... (ID: key-mantl)
aws_vpc.main: Refreshing state... (ID: vpc-711d7517)
aws_iam_role.control_role: Refreshing state... (ID: mantl-control-role)
aws_iam_role_policy.control_policy: Refreshing state... (ID: mantl-control-role:mantl-control-policy)
aws_internet_gateway.main: Refreshing state... (ID: igw-fd773b9a)
aws_subnet.main.2: Refreshing state... (ID: subnet-d6da998d)
aws_subnet.main.1: Refreshing state... (ID: subnet-18aa137e)
aws_subnet.main.0: Refreshing state... (ID: subnet-a4835dec)
aws_security_group.ui: Refreshing state... (ID: sg-3384484e)
aws_security_group.control: Refreshing state... (ID: sg-5b814d26)
aws_route_table.main: Refreshing state... (ID: rtb-8d7caaf4)
aws_main_route_table_association.main: Refreshing state... (ID: rtbassoc-153c5b6d)
aws_route_table_association.main.2: Refreshing state... (ID: rtbassoc-9a3e59e2)
aws_route_table_association.main.1: Refreshing state... (ID: rtbassoc-6a3c5b12)
aws_route_table_association.main.0: Refreshing state... (ID: rtbassoc-1b3f5863)
module.iam-profiles.aws_iam_instance_profile.control_profile: Creating...
  arn:         "" => "<computed>"
  create_date: "" => "<computed>"
  name:        "" => "mantl-control-profile"
  path:        "" => "/"
  role:        "" => "mantl-control-role"
  roles.#:     "" => "<computed>"
  unique_id:   "" => "<computed>"
module.iam-profiles.aws_iam_instance_profile.control_profile: Creation complete (ID: mantl-control-profile)
aws_instance.control_node: Creating...
  ami:                                       "" => "ami-d2c924b2"
  associate_public_ip_address:               "" => "true"
  availability_zone:                         "" => "<computed>"
  ebs_block_device.#:                        "" => "<computed>"
  ephemeral_block_device.#:                  "" => "<computed>"
  iam_instance_profile:                      "" => "mantl-control-profile"
  instance_state:                            "" => "<computed>"
  instance_type:                             "" => "m3.medium"
  ipv6_address_count:                        "" => "<computed>"
  ipv6_addresses.#:                          "" => "<computed>"
  key_name:                                  "" => "key-mantl"
  network_interface.#:                       "" => "<computed>"
  network_interface_id:                      "" => "<computed>"
  placement_group:                           "" => "<computed>"
  primary_network_interface_id:              "" => "<computed>"
  private_dns:                               "" => "<computed>"
  private_ip:                                "" => "<computed>"
  public_dns:                                "" => "<computed>"
  public_ip:                                 "" => "<computed>"
  root_block_device.#:                       "" => "1"
  root_block_device.0.delete_on_termination: "" => "true"
  root_block_device.0.iops:                  "" => "<computed>"
  root_block_device.0.volume_size:           "" => "20"
  root_block_device.0.volume_type:           "" => "gp2"
  security_groups.#:                         "" => "<computed>"
  source_dest_check:                         "" => "true"
  subnet_id:                                 "" => "subnet-a4835dec"
  tags.%:                                    "" => "5"
  tags.KubernetesCluster:                    "" => "mantl"
  tags.Name:                                 "" => "mantl-control-01"
  tags.dc:                                   "" => "aws-us-west-2"
  tags.role:                                 "" => "control"
  tags.sshUser:                              "" => "centos"
  tenancy:                                   "" => "<computed>"
  volume_tags.%:                             "" => "<computed>"
  vpc_security_group_ids.#:                  "" => "3"
  vpc_security_group_ids.2973774538:         "" => "sg-3384484e"
  vpc_security_group_ids.3848257889:         "" => "sg-58814d25"
  vpc_security_group_ids.4227016226:         "" => "sg-5b814d26"
aws_instance.control_node: Still creating... (10s elapsed)
aws_instance.control_node: Still creating... (20s elapsed)
aws_instance.control_node: Still creating... (30s elapsed)
aws_instance.control_node: Still creating... (40s elapsed)
aws_instance.control_node: Creation complete (ID: i-01774e816ffaf75ab)
module.route53.aws_route53_record.dns-control: Creating...
  fqdn:               "" => "<computed>"
  name:               "" => "mantl-control-01.node.hongqi.com"
  records.#:          "" => "1"
  records.4183066547: "" => "52.40.141.216"
  ttl:                "" => "60"
  type:               "" => "A"
  zone_id:            "" => "Z15OHQVEEQ76RR"
module.route53.aws_route53_record.dns-control-group: Creating...
  fqdn:               "" => "<computed>"
  name:               "" => "control.dev.hongqi.com"
  records.#:          "" => "1"
  records.4183066547: "" => "52.40.141.216"
  ttl:                "" => "60"
  type:               "" => "A"
  zone_id:            "" => "Z15OHQVEEQ76RR"
module.route53.aws_route53_record.dns-control-group: Still creating... (10s elapsed)
module.route53.aws_route53_record.dns-control: Still creating... (10s elapsed)
module.route53.aws_route53_record.dns-control-group: Still creating... (20s elapsed)
module.route53.aws_route53_record.dns-control: Still creating... (20s elapsed)
module.route53.aws_route53_record.dns-control-group: Still creating... (30s elapsed)
module.route53.aws_route53_record.dns-control: Still creating... (30s elapsed)
module.route53.aws_route53_record.dns-control-group: Still creating... (40s elapsed)
module.route53.aws_route53_record.dns-control: Still creating... (40s elapsed)
module.route53.aws_route53_record.dns-control: Creation complete (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A)
module.route53.aws_route53_record.dns-control-group: Creation complete (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A)

Apply complete! Resources: 4 added, 0 changed, 0 destroyed.

The state of your infrastructure has been saved to the path
below. This state is required to modify and destroy your
infrastructure, so keep it safe. To inspect the complete state
use the `terraform show` command.

State path: 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ ls
-1					Allow inbound traffic for control nodes	mantl-control-profile
0					Allow inbound traffic for worker nodes	mantl-ui
1					README					mantl-worker
2					ami-d2c924b2				rtb-e8d20491
20					aws-us-west-2				sg-75519308
22					aws.tf					sg-8b5795f6
3					centos					sg-c05795bd
4400					control					subnet-1402dd5c
443					false					subnet-8b2b95ed
5					gp2					subnet-eb6f2cb0
5050					icmp					tcp
6					igw-922468f5				terraform
7					key-mantl				terraform.tfstate
80					m3.medium				terraform.tfstate.backup
8080					mantl					true
8500					mantl-control				vpc-5699f030
<computed>				mantl-control-01
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ ll
total 128
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 -1
drwxr-xr-x  53 hongqizhang  staff   1802 Sep 24 23:11 .
drwxr-xr-x  20 hongqizhang  staff    680 Aug 18 00:12 ..
drwxr-xr-x   3 hongqizhang  staff    102 Sep 24 21:47 .terraform
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 0
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 1
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 2
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 20
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 22
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 3
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 4400
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 443
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 5
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 5050
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 6
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 7
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 80
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 8080
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 8500
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 <computed>
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 Allow inbound traffic for control nodes
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 Allow inbound traffic for worker nodes
-rw-r--r--   1 hongqizhang  staff    313 Jul 14 09:00 README
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 ami-d2c924b2
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 aws-us-west-2
-rw-r--r--   1 hongqizhang  staff   3870 Sep 24 22:19 aws.tf
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 centos
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 control
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 false
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 gp2
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 icmp
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 igw-922468f5
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 key-mantl
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 m3.medium
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 mantl
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 mantl-control
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 mantl-control-01
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 mantl-control-profile
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 mantl-ui
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 mantl-worker
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 rtb-e8d20491
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 sg-75519308
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 sg-8b5795f6
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 sg-c05795bd
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 subnet-1402dd5c
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 subnet-8b2b95ed
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 subnet-eb6f2cb0
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 tcp
drwxr-xr-x  20 hongqizhang  staff    680 Jul 14 09:36 terraform
-rw-r--r--   1 hongqizhang  staff  30204 Sep 24 23:11 terraform.tfstate
-rw-r--r--   1 hongqizhang  staff  23097 Sep 24 23:09 terraform.tfstate.backup
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 true
-rw-r--r--   1 hongqizhang  staff      0 Sep 24 14:50 vpc-5699f030
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ cd terraform/aws
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform/terraform/aws$ tree
.
├── aws.tf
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
│   └── main.tf
└── vpc
    └── main.tf

7 directories, 7 files
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform/terraform/aws$ vim security_groups/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform/terraform/aws$ vim route53/dns/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform/terraform/aws$ vim instance/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform/terraform/aws$ cd
hongqizhang@hongqis-MacBook-Pro:~$ cd testbed/
hongqizhang@hongqis-MacBook-Pro:~/testbed$ terraform destroy
Do you really want to destroy?
  Terraform will delete all your managed infrastructure.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes


Destroy complete! Resources: 0 destroyed.
hongqizhang@hongqis-MacBook-Pro:~/testbed$ terraform apply
No configuration files found!

Apply requires configuration to be present. Applying without a configuration
would mark everything for destruction, which is normally not what is desired.
If you would like to destroy everything, please run 'terraform destroy' instead
which does not require any configuration files.
hongqizhang@hongqis-MacBook-Pro:~/testbed$ cd terraform
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform destroy
Do you really want to destroy?
  Terraform will delete all your managed infrastructure.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes

aws_key_pair.deployer: Refreshing state... (ID: key-mantl)
aws_vpc.main: Refreshing state... (ID: vpc-711d7517)
aws_iam_role.control_role: Refreshing state... (ID: mantl-control-role)
aws_iam_instance_profile.control_profile: Refreshing state... (ID: mantl-control-profile)
aws_iam_role_policy.control_policy: Refreshing state... (ID: mantl-control-role:mantl-control-policy)
aws_internet_gateway.main: Refreshing state... (ID: igw-fd773b9a)
aws_subnet.main.1: Refreshing state... (ID: subnet-18aa137e)
aws_subnet.main.0: Refreshing state... (ID: subnet-a4835dec)
aws_subnet.main.2: Refreshing state... (ID: subnet-d6da998d)
aws_security_group.ui: Refreshing state... (ID: sg-3384484e)
aws_security_group.control: Refreshing state... (ID: sg-5b814d26)
aws_route_table.main: Refreshing state... (ID: rtb-8d7caaf4)
aws_instance.control_node: Refreshing state... (ID: i-01774e816ffaf75ab)
aws_main_route_table_association.main: Refreshing state... (ID: rtbassoc-153c5b6d)
aws_route_table_association.main.0: Refreshing state... (ID: rtbassoc-1b3f5863)
aws_route_table_association.main.1: Refreshing state... (ID: rtbassoc-6a3c5b12)
aws_route_table_association.main.2: Refreshing state... (ID: rtbassoc-9a3e59e2)
aws_route53_record.dns-control: Refreshing state... (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A)
aws_route53_record.dns-control-group: Refreshing state... (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A)
module.route53.aws_route53_record.dns-control-group: Destroying... (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A)
module.route53.aws_route53_record.dns-control: Destroying... (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A)
module.iam-profiles.aws_iam_role_policy.control_policy: Destroying... (ID: mantl-control-role:mantl-control-policy)
module.vpc.aws_main_route_table_association.main: Destroying... (ID: rtbassoc-153c5b6d)
module.vpc.aws_route_table_association.main.0: Destroying... (ID: rtbassoc-1b3f5863)
module.vpc.aws_route_table_association.main.1: Destroying... (ID: rtbassoc-6a3c5b12)
module.vpc.aws_route_table_association.main.2: Destroying... (ID: rtbassoc-9a3e59e2)
module.vpc.aws_route_table_association.main.0: Destruction complete
module.vpc.aws_route_table_association.main.2: Destruction complete
module.vpc.aws_main_route_table_association.main: Destruction complete
module.vpc.aws_route_table_association.main.1: Destruction complete
module.vpc.aws_route_table.main: Destroying... (ID: rtb-8d7caaf4)
module.iam-profiles.aws_iam_role_policy.control_policy: Destruction complete
module.vpc.aws_route_table.main: Destruction complete
module.vpc.aws_internet_gateway.main: Destroying... (ID: igw-fd773b9a)
module.route53.aws_route53_record.dns-control: Still destroying... (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A, 10s elapsed)
module.route53.aws_route53_record.dns-control-group: Still destroying... (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A, 10s elapsed)
module.vpc.aws_internet_gateway.main: Still destroying... (ID: igw-fd773b9a, 10s elapsed)
module.vpc.aws_internet_gateway.main: Destruction complete
module.route53.aws_route53_record.dns-control: Still destroying... (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A, 20s elapsed)
module.route53.aws_route53_record.dns-control-group: Still destroying... (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A, 20s elapsed)
module.route53.aws_route53_record.dns-control: Still destroying... (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A, 30s elapsed)
module.route53.aws_route53_record.dns-control-group: Still destroying... (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A, 30s elapsed)
module.route53.aws_route53_record.dns-control-group: Still destroying... (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A, 40s elapsed)
module.route53.aws_route53_record.dns-control: Still destroying... (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A, 40s elapsed)
module.route53.aws_route53_record.dns-control: Destruction complete
module.route53.aws_route53_record.dns-control-group: Destruction complete
aws_instance.control_node: Destroying... (ID: i-01774e816ffaf75ab)
aws_instance.control_node: Still destroying... (ID: i-01774e816ffaf75ab, 10s elapsed)
aws_instance.control_node: Destruction complete
aws_key_pair.deployer: Destroying... (ID: key-mantl)
module.vpc.aws_subnet.main.0: Destroying... (ID: subnet-a4835dec)
module.vpc.aws_subnet.main.2: Destroying... (ID: subnet-d6da998d)
module.iam-profiles.aws_iam_instance_profile.control_profile: Destroying... (ID: mantl-control-profile)
module.vpc.aws_subnet.main.1: Destroying... (ID: subnet-18aa137e)
module.security-groups.aws_security_group.control: Destroying... (ID: sg-5b814d26)
module.security-groups.aws_security_group.ui: Destroying... (ID: sg-3384484e)
aws_key_pair.deployer: Destruction complete
module.vpc.aws_subnet.main.2: Destruction complete
module.vpc.aws_subnet.main.1: Destruction complete
module.vpc.aws_subnet.main.0: Destruction complete
module.security-groups.aws_security_group.ui: Destruction complete
module.security-groups.aws_security_group.control: Destruction complete
module.vpc.aws_vpc.main: Destroying... (ID: vpc-711d7517)
module.vpc.aws_vpc.main: Destruction complete
module.iam-profiles.aws_iam_instance_profile.control_profile: Destruction complete
module.iam-profiles.aws_iam_role.control_role: Destroying... (ID: mantl-control-role)
module.iam-profiles.aws_iam_role.control_role: Destruction complete

Destroy complete! Resources: 19 destroyed.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ fg control_iam_instance_profile
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: nodes: No such file or directory
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: worker: No such file or directory
grep: nodes: No such file or directory
./aws.tf:95:  iam_instance_profile = "${module.iam-profiles.control_iam_instance_profile}"
./terraform/aws/aws.tf:105:  iam_instance_profile = "${module.iam-profiles.control_iam_instance_profile}"
./terraform/aws/iam/main.tf:51:output "control_iam_instance_profile" {
./terraform/aws.sample.tf:87:  iam_profile = "${module.iam-profiles.control_iam_instance_profile}"
./terraform.tfstate.backup:107:                "control_iam_instance_profile": {
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws
aws-us-west-2  aws.tf         
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/
aws.tf           iam/             instance/        route53/         security_groups/ ssh/             vpc/             
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/iam/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ cd ..
hongqizhang@hongqis-MacBook-Pro:~/testbed$ cd ..
hongqizhang@hongqis-MacBook-Pro:~$ cd cloudtestbed/
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ ls
README.md	bash		cpp		golan		my.py		shef		webappdb
ansiable	bootstrap	dockcomp	java		puppet		terraform
ansible		cmake		dockfile	makeloop	python		terratest
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ vim aws.tf
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ cd terraform/
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/terraform$ cd ..
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ cd ..
hongqizhang@hongqis-MacBook-Pro:~$ cd testbed/
hongqizhang@hongqis-MacBook-Pro:~/testbed$ vim terraform/aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed$ terraform get
Error loading configuration: No Terraform configuration files found in directory: /Users/hongqizhang/testbed
hongqizhang@hongqis-MacBook-Pro:~/testbed$ cd terraform
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform get
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/vpc
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/security_groups
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/iam
Get: file:///Users/hongqizhang/testbed/terraform/terraform/aws/route53/dns
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform plan
1 error(s) occurred:

* module root: 
    module route53: required variable "edge_count" not set
    module route53: required variable "worker_count" not set
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ fg edge_count
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: nodes: No such file or directory
grep: ./Allow: No such file or directory
grep: inbound: No such file or directory
grep: traffic: No such file or directory
grep: for: No such file or directory
grep: worker: No such file or directory
grep: nodes: No such file or directory
./aws.tf:19:variable "edge_count" { default = 2 }
./aws.tf:97:  #`edge_count = "${var.edge_count}"
./terraform/aws/aws.tf:10:variable "edge_count" {default = 2}
./terraform/aws/aws.tf:235:  count = "${var.edge_count}"
./terraform/aws/aws.tf:249:  count = "${var.edge_count}"
./terraform/aws/aws.tf:277:  count = "${var.edge_count}"
./terraform/aws/route53/dns/main.tf:6:variable edge_count {}
./terraform/aws.sample.tf:19:variable "edge_count" { default = 2 }
./terraform/aws.sample.tf:103:  count = "${var.edge_count}"
./terraform/aws.sample.tf:169:  edge_count = "${var.edge_count}"
./terraform/clc.sample.tf:4:variable edge_count { default = 1 }
./terraform/clc.sample.tf:36:  count = "${var.edge_count}"
./terraform/cloudflare/main.tf:6:variable edge_count {}
./terraform/cloudflare/main.tf:44:  count = "${var.edge_count}"
./terraform/cloudflare/main.tf:63:  count = "${var.edge_count}"
./terraform/dnsimple/dns/main.tf:6:variable edge_count {}
./terraform/dnsimple/dns/main.tf:26:  count = "${var.edge_count}"
./terraform/dnsimple/dns/main.tf:63:  count = "${var.edge_count}"
./terraform/gce/dns/main.tf:6:variable edge_count {}
./terraform/gce/dns/main.tf:31:  count = "${var.edge_count}"
./terraform/gce/gce.tf:10:variable "edge_count" {default = 2}
./terraform/gce/gce.tf:108:  count = "${var.edge_count}"
./terraform/gce/gce.tf:289:  count = "${var.edge_count}"
./terraform/gce.sample.tf:4:variable "edge_count" { default = 1}
./terraform/gce.sample.tf:63:  count = "${var.edge_count}"
./terraform/gce.sample.tf:117:  edge_count = "${var.edge_count}"
./terraform/openstack-modules.sample.tf:9:variable edge_count { default = "2"}       # load balancer nodes
./terraform/openstack-modules.sample.tf:73:  count = "${var.edge_count}"
./terraform/openstack-modules.sample.tf:125:  count = "${var.edge_count}"
./terraform/softlayer/hosts/main.tf:6:variable edge_count { default = 2 }
./terraform/softlayer/hosts/main.tf:47:  count = "${var.edge_count}"
./terraform/softlayer.sample.tf:19:  edge_count = 2
./terraform/triton.sample.tf:10:variable edge_count { default = 1 }
./terraform/triton.sample.tf:76:  count           = "${var.edge_count}"
./terraform/vsphere/main.tf:20:variable "edge_count" {default = 2}
./terraform/vsphere/main.tf:213:  count = "${var.edge_count}"
./terraform/vsphere.sample.tf:23:  edge_count = 2
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform plan
1 error(s) occurred:

* module root: 
    module route53: required variable "worker_count" not set
    module route53: required variable "edge_count" not set
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/route53/dns/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform plan
Refreshing Terraform state in-memory prior to plan...
The refreshed state will be used to calculate this plan, but will not be
persisted to local or remote state storage.

The Terraform execution plan has been generated and is shown below.
Resources are shown in alphabetical order for quick scanning. Green resources
will be created (or destroyed and then created if an existing resource
exists), yellow resources are being changed in-place, and red resources
will be destroyed. Cyan entries are data sources to be read.

Note: You didn't specify an "-out" parameter to save this plan, so when
"apply" is called, Terraform can't guarantee this is what will execute.

+ aws_instance.control_node
    ami:                                       "ami-d2c924b2"
    associate_public_ip_address:               "true"
    availability_zone:                         "<computed>"
    ebs_block_device.#:                        "<computed>"
    ephemeral_block_device.#:                  "<computed>"
    iam_instance_profile:                      "mantl-control-profile"
    instance_state:                            "<computed>"
    instance_type:                             "m3.medium"
    ipv6_address_count:                        "<computed>"
    ipv6_addresses.#:                          "<computed>"
    key_name:                                  "${aws_key_pair.deployer.id}"
    network_interface.#:                       "<computed>"
    network_interface_id:                      "<computed>"
    placement_group:                           "<computed>"
    primary_network_interface_id:              "<computed>"
    private_dns:                               "<computed>"
    private_ip:                                "<computed>"
    public_dns:                                "<computed>"
    public_ip:                                 "<computed>"
    root_block_device.#:                       "1"
    root_block_device.0.delete_on_termination: "true"
    root_block_device.0.iops:                  "<computed>"
    root_block_device.0.volume_size:           "20"
    root_block_device.0.volume_type:           "gp2"
    security_groups.#:                         "<computed>"
    source_dest_check:                         "true"
    subnet_id:                                 "${element(split(\",\", \"${module.vpc.subnet_ids}\"), count.index)}"
    tags.%:                                    "5"
    tags.KubernetesCluster:                    "mantl"
    tags.Name:                                 "mantl-control-01"
    tags.dc:                                   "aws-us-west-2"
    tags.role:                                 "control"
    tags.sshUser:                              "centos"
    tenancy:                                   "<computed>"
    volume_tags.%:                             "<computed>"
    vpc_security_group_ids.#:                  "<computed>"

+ aws_key_pair.deployer
    fingerprint: "<computed>"
    key_name:    "key-mantl"
    public_key:  "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDh/pa8IkN1vfFIIgjYoD0pTd7QQvzNpG9aI80xGdX+CukGiHl1tFDDDz8atE/3pT25zGhXqlryl2yB54iknP48eiIpg8Pgn5zrNNbeJqBhIFmpuLIMPKpgnSSnYUoqGeCGiTWwEnQM2DRJt8RDvQch6Akw3+XiUhc4PlYDGzU4CptuDLz03PJGg85tEQA+4Kthr5mu16rtr0jg1VumLhs67d54ZVPI0HnK5Nc3a4qXvEtqPwYq7ecaPE7AqWb/UJshakKp05OjL6JXExAviIZ8Tro2GJMj3hfQA4rdnWSQ599lwm/crJXG5fLfdxVTkyQVQCGq/c3FKvpXtR5eL26p hongqizhang@hongqis-MacBook-Pro.local"

+ module.iam-profiles.aws_iam_instance_profile.control_profile
    arn:         "<computed>"
    create_date: "<computed>"
    name:        "mantl-control-profile"
    path:        "/"
    role:        "mantl-control-role"
    roles.#:     "<computed>"
    unique_id:   "<computed>"

+ module.iam-profiles.aws_iam_role.control_role
    arn:                "<computed>"
    assume_role_policy: "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Principal\": { \"Service\": \"ec2.amazonaws.com\"},\n      \"Action\": \"sts:AssumeRole\"\n    }\n  ]\n}\n"
    create_date:        "<computed>"
    name:               "mantl-control-role"
    path:               "/"
    unique_id:          "<computed>"

+ module.iam-profiles.aws_iam_role_policy.control_policy
    name:   "mantl-control-policy"
    policy: "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"ec2:*\"],\n      \"Resource\": [\"*\"]\n    },\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"elasticloadbalancing:*\"],\n      \"Resource\": [\"*\"]\n    },\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"route53:*\"],\n      \"Resource\": [\"*\"]\n    }\n  ]\n}\n"
    role:   "${aws_iam_role.control_role.id}"

+ module.vpc.aws_internet_gateway.main
    tags.%:                 "2"
    tags.KubernetesCluster: "mantl"
    tags.Name:              "mantl"
    vpc_id:                 "${aws_vpc.main.id}"

+ module.vpc.aws_main_route_table_association.main
    original_route_table_id: "<computed>"
    route_table_id:          "${aws_route_table.main.id}"
    vpc_id:                  "${aws_vpc.main.id}"

+ module.vpc.aws_route_table.main
    route.#:                                     "1"
    route.~2669911383.cidr_block:                "0.0.0.0/0"
    route.~2669911383.egress_only_gateway_id:    ""
    route.~2669911383.gateway_id:                "${aws_internet_gateway.main.id}"
    route.~2669911383.instance_id:               ""
    route.~2669911383.ipv6_cidr_block:           ""
    route.~2669911383.nat_gateway_id:            ""
    route.~2669911383.network_interface_id:      ""
    route.~2669911383.vpc_peering_connection_id: ""
    tags.%:                                      "2"
    tags.KubernetesCluster:                      "mantl"
    tags.Name:                                   "mantl"
    vpc_id:                                      "${aws_vpc.main.id}"

+ module.vpc.aws_route_table_association.main.0
    route_table_id: "${aws_route_table.main.id}"
    subnet_id:      "${element(aws_subnet.main.*.id, count.index)}"

+ module.vpc.aws_route_table_association.main.1
    route_table_id: "${aws_route_table.main.id}"
    subnet_id:      "${element(aws_subnet.main.*.id, count.index)}"

+ module.vpc.aws_route_table_association.main.2
    route_table_id: "${aws_route_table.main.id}"
    subnet_id:      "${element(aws_subnet.main.*.id, count.index)}"

+ module.vpc.aws_subnet.main.0
    assign_ipv6_address_on_creation: "false"
    availability_zone:               "us-west-2a"
    cidr_block:                      "10.1.1.0/24"
    ipv6_cidr_block:                 "<computed>"
    ipv6_cidr_block_association_id:  "<computed>"
    map_public_ip_on_launch:         "false"
    tags.%:                          "2"
    tags.KubernetesCluster:          "mantl"
    tags.Name:                       "mantl"
    vpc_id:                          "${aws_vpc.main.id}"

+ module.vpc.aws_subnet.main.1
    assign_ipv6_address_on_creation: "false"
    availability_zone:               "us-west-2b"
    cidr_block:                      "10.1.2.0/24"
    ipv6_cidr_block:                 "<computed>"
    ipv6_cidr_block_association_id:  "<computed>"
    map_public_ip_on_launch:         "false"
    tags.%:                          "2"
    tags.KubernetesCluster:          "mantl"
    tags.Name:                       "mantl"
    vpc_id:                          "${aws_vpc.main.id}"

+ module.vpc.aws_subnet.main.2
    assign_ipv6_address_on_creation: "false"
    availability_zone:               "us-west-2c"
    cidr_block:                      "10.1.3.0/24"
    ipv6_cidr_block:                 "<computed>"
    ipv6_cidr_block_association_id:  "<computed>"
    map_public_ip_on_launch:         "false"
    tags.%:                          "2"
    tags.KubernetesCluster:          "mantl"
    tags.Name:                       "mantl"
    vpc_id:                          "${aws_vpc.main.id}"

+ module.vpc.aws_vpc.main
    assign_generated_ipv6_cidr_block: "false"
    cidr_block:                       "10.1.0.0/21"
    default_network_acl_id:           "<computed>"
    default_route_table_id:           "<computed>"
    default_security_group_id:        "<computed>"
    dhcp_options_id:                  "<computed>"
    enable_classiclink:               "<computed>"
    enable_dns_hostnames:             "true"
    enable_dns_support:               "true"
    instance_tenancy:                 "<computed>"
    ipv6_association_id:              "<computed>"
    ipv6_cidr_block:                  "<computed>"
    main_route_table_id:              "<computed>"
    tags.%:                           "2"
    tags.KubernetesCluster:           "mantl"
    tags.Name:                        "mantl"

+ module.security-groups.aws_security_group.control
    description:                           "Allow inbound traffic for control nodes"
    egress.#:                              "<computed>"
    ingress.#:                             "6"
    ingress.137880784.cidr_blocks.#:       "1"
    ingress.137880784.cidr_blocks.0:       "0.0.0.0/0"
    ingress.137880784.from_port:           "5050"
    ingress.137880784.ipv6_cidr_blocks.#:  "0"
    ingress.137880784.protocol:            "tcp"
    ingress.137880784.security_groups.#:   "0"
    ingress.137880784.self:                "false"
    ingress.137880784.to_port:             "5050"
    ingress.1799340084.cidr_blocks.#:      "1"
    ingress.1799340084.cidr_blocks.0:      "0.0.0.0/0"
    ingress.1799340084.from_port:          "-1"
    ingress.1799340084.ipv6_cidr_blocks.#: "0"
    ingress.1799340084.protocol:           "icmp"
    ingress.1799340084.security_groups.#:  "0"
    ingress.1799340084.self:               "false"
    ingress.1799340084.to_port:            "-1"
    ingress.2541437006.cidr_blocks.#:      "1"
    ingress.2541437006.cidr_blocks.0:      "0.0.0.0/0"
    ingress.2541437006.from_port:          "22"
    ingress.2541437006.ipv6_cidr_blocks.#: "0"
    ingress.2541437006.protocol:           "tcp"
    ingress.2541437006.security_groups.#:  "0"
    ingress.2541437006.self:               "false"
    ingress.2541437006.to_port:            "22"
    ingress.3482902040.cidr_blocks.#:      "1"
    ingress.3482902040.cidr_blocks.0:      "0.0.0.0/0"
    ingress.3482902040.from_port:          "8500"
    ingress.3482902040.ipv6_cidr_blocks.#: "0"
    ingress.3482902040.protocol:           "tcp"
    ingress.3482902040.security_groups.#:  "0"
    ingress.3482902040.self:               "false"
    ingress.3482902040.to_port:            "8500"
    ingress.516175195.cidr_blocks.#:       "1"
    ingress.516175195.cidr_blocks.0:       "0.0.0.0/0"
    ingress.516175195.from_port:           "8080"
    ingress.516175195.ipv6_cidr_blocks.#:  "0"
    ingress.516175195.protocol:            "tcp"
    ingress.516175195.security_groups.#:   "0"
    ingress.516175195.self:                "false"
    ingress.516175195.to_port:             "8080"
    ingress.871967094.cidr_blocks.#:       "1"
    ingress.871967094.cidr_blocks.0:       "0.0.0.0/0"
    ingress.871967094.from_port:           "4400"
    ingress.871967094.ipv6_cidr_blocks.#:  "0"
    ingress.871967094.protocol:            "tcp"
    ingress.871967094.security_groups.#:   "0"
    ingress.871967094.self:                "false"
    ingress.871967094.to_port:             "4400"
    name:                                  "mantl-control"
    owner_id:                              "<computed>"
    tags.%:                                "1"
    tags.KubernetesCluster:                "mantl"
    vpc_id:                                "${var.vpc_id}"

+ module.security-groups.aws_security_group.ui
    description:                           "Allow inbound traffic for Mantl UI"
    egress.#:                              "<computed>"
    ingress.#:                             "3"
    ingress.2214680975.cidr_blocks.#:      "1"
    ingress.2214680975.cidr_blocks.0:      "0.0.0.0/0"
    ingress.2214680975.from_port:          "80"
    ingress.2214680975.ipv6_cidr_blocks.#: "0"
    ingress.2214680975.protocol:           "tcp"
    ingress.2214680975.security_groups.#:  "0"
    ingress.2214680975.self:               "false"
    ingress.2214680975.to_port:            "80"
    ingress.2617001939.cidr_blocks.#:      "1"
    ingress.2617001939.cidr_blocks.0:      "0.0.0.0/0"
    ingress.2617001939.from_port:          "443"
    ingress.2617001939.ipv6_cidr_blocks.#: "0"
    ingress.2617001939.protocol:           "tcp"
    ingress.2617001939.security_groups.#:  "0"
    ingress.2617001939.self:               "false"
    ingress.2617001939.to_port:            "443"
    ingress.3482902040.cidr_blocks.#:      "1"
    ingress.3482902040.cidr_blocks.0:      "0.0.0.0/0"
    ingress.3482902040.from_port:          "8500"
    ingress.3482902040.ipv6_cidr_blocks.#: "0"
    ingress.3482902040.protocol:           "tcp"
    ingress.3482902040.security_groups.#:  "0"
    ingress.3482902040.self:               "false"
    ingress.3482902040.to_port:            "8500"
    name:                                  "mantl-ui"
    owner_id:                              "<computed>"
    tags.%:                                "1"
    tags.KubernetesCluster:                "mantl"
    vpc_id:                                "${var.vpc_id}"

+ module.route53.aws_route53_record.dns-control
    fqdn:      "<computed>"
    name:      "mantl-control-01.node.hongqi.com"
    records.#: "<computed>"
    ttl:       "60"
    type:      "A"
    zone_id:   "Z15OHQVEEQ76RR"

+ module.route53.aws_route53_record.dns-control-group
    fqdn:      "<computed>"
    name:      "control.dev.hongqi.com"
    records.#: "<computed>"
    ttl:       "60"
    type:      "A"
    zone_id:   "Z15OHQVEEQ76RR"


Plan: 19 to add, 0 to change, 0 to destroy.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform apply
aws_key_pair.deployer: Creating...
  fingerprint: "" => "<computed>"
  key_name:    "" => "key-mantl"
  public_key:  "" => "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDh/pa8IkN1vfFIIgjYoD0pTd7QQvzNpG9aI80xGdX+CukGiHl1tFDDDz8atE/3pT25zGhXqlryl2yB54iknP48eiIpg8Pgn5zrNNbeJqBhIFmpuLIMPKpgnSSnYUoqGeCGiTWwEnQM2DRJt8RDvQch6Akw3+XiUhc4PlYDGzU4CptuDLz03PJGg85tEQA+4Kthr5mu16rtr0jg1VumLhs67d54ZVPI0HnK5Nc3a4qXvEtqPwYq7ecaPE7AqWb/UJshakKp05OjL6JXExAviIZ8Tro2GJMj3hfQA4rdnWSQ599lwm/crJXG5fLfdxVTkyQVQCGq/c3FKvpXtR5eL26p hongqizhang@hongqis-MacBook-Pro.local"
aws_key_pair.deployer: Creation complete (ID: key-mantl)
module.vpc.aws_vpc.main: Creating...
  assign_generated_ipv6_cidr_block: "" => "false"
  cidr_block:                       "" => "10.1.0.0/21"
  default_network_acl_id:           "" => "<computed>"
  default_route_table_id:           "" => "<computed>"
  default_security_group_id:        "" => "<computed>"
  dhcp_options_id:                  "" => "<computed>"
  enable_classiclink:               "" => "<computed>"
  enable_dns_hostnames:             "" => "true"
  enable_dns_support:               "" => "true"
  instance_tenancy:                 "" => "<computed>"
  ipv6_association_id:              "" => "<computed>"
  ipv6_cidr_block:                  "" => "<computed>"
  main_route_table_id:              "" => "<computed>"
  tags.%:                           "" => "2"
  tags.KubernetesCluster:           "" => "mantl"
  tags.Name:                        "" => "mantl"
module.iam-profiles.aws_iam_role.control_role: Creating...
  arn:                "" => "<computed>"
  assume_role_policy: "" => "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Principal\": { \"Service\": \"ec2.amazonaws.com\"},\n      \"Action\": \"sts:AssumeRole\"\n    }\n  ]\n}\n"
  create_date:        "" => "<computed>"
  name:               "" => "mantl-control-role"
  path:               "" => "/"
  unique_id:          "" => "<computed>"
module.iam-profiles.aws_iam_role.control_role: Creation complete (ID: mantl-control-role)
module.iam-profiles.aws_iam_role_policy.control_policy: Creating...
  name:   "" => "mantl-control-policy"
  policy: "" => "{\n  \"Version\": \"2012-10-17\",\n  \"Statement\": [\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"ec2:*\"],\n      \"Resource\": [\"*\"]\n    },\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"elasticloadbalancing:*\"],\n      \"Resource\": [\"*\"]\n    },\n    {\n      \"Effect\": \"Allow\",\n      \"Action\": [\"route53:*\"],\n      \"Resource\": [\"*\"]\n    }\n  ]\n}\n"
  role:   "" => "mantl-control-role"
module.iam-profiles.aws_iam_instance_profile.control_profile: Creating...
  arn:         "" => "<computed>"
  create_date: "" => "<computed>"
  name:        "" => "mantl-control-profile"
  path:        "" => "/"
  role:        "" => "mantl-control-role"
  roles.#:     "" => "<computed>"
  unique_id:   "" => "<computed>"
module.iam-profiles.aws_iam_role_policy.control_policy: Creation complete (ID: mantl-control-role:mantl-control-policy)
module.iam-profiles.aws_iam_instance_profile.control_profile: Creation complete (ID: mantl-control-profile)
module.vpc.aws_vpc.main: Still creating... (10s elapsed)
module.vpc.aws_vpc.main: Still creating... (20s elapsed)
module.vpc.aws_vpc.main: Creation complete (ID: vpc-73d0a415)
module.vpc.aws_internet_gateway.main: Creating...
  tags.%:                 "0" => "2"
  tags.KubernetesCluster: "" => "mantl"
  tags.Name:              "" => "mantl"
  vpc_id:                 "" => "vpc-73d0a415"
module.vpc.aws_subnet.main.1: Creating...
  assign_ipv6_address_on_creation: "" => "false"
  availability_zone:               "" => "us-west-2b"
  cidr_block:                      "" => "10.1.2.0/24"
  ipv6_cidr_block:                 "" => "<computed>"
  ipv6_cidr_block_association_id:  "" => "<computed>"
  map_public_ip_on_launch:         "" => "false"
  tags.%:                          "" => "2"
  tags.KubernetesCluster:          "" => "mantl"
  tags.Name:                       "" => "mantl"
  vpc_id:                          "" => "vpc-73d0a415"
module.vpc.aws_subnet.main.2: Creating...
  assign_ipv6_address_on_creation: "" => "false"
  availability_zone:               "" => "us-west-2c"
  cidr_block:                      "" => "10.1.3.0/24"
  ipv6_cidr_block:                 "" => "<computed>"
  ipv6_cidr_block_association_id:  "" => "<computed>"
  map_public_ip_on_launch:         "" => "false"
  tags.%:                          "" => "2"
  tags.KubernetesCluster:          "" => "mantl"
  tags.Name:                       "" => "mantl"
  vpc_id:                          "" => "vpc-73d0a415"
module.vpc.aws_subnet.main.0: Creating...
  assign_ipv6_address_on_creation: "" => "false"
  availability_zone:               "" => "us-west-2a"
  cidr_block:                      "" => "10.1.1.0/24"
  ipv6_cidr_block:                 "" => "<computed>"
  ipv6_cidr_block_association_id:  "" => "<computed>"
  map_public_ip_on_launch:         "" => "false"
  tags.%:                          "" => "2"
  tags.KubernetesCluster:          "" => "mantl"
  tags.Name:                       "" => "mantl"
  vpc_id:                          "" => "vpc-73d0a415"
module.security-groups.aws_security_group.ui: Creating...
  description:                           "" => "Allow inbound traffic for Mantl UI"
  egress.#:                              "" => "<computed>"
  ingress.#:                             "" => "3"
  ingress.2214680975.cidr_blocks.#:      "" => "1"
  ingress.2214680975.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.2214680975.from_port:          "" => "80"
  ingress.2214680975.ipv6_cidr_blocks.#: "" => "0"
  ingress.2214680975.protocol:           "" => "tcp"
  ingress.2214680975.security_groups.#:  "" => "0"
  ingress.2214680975.self:               "" => "false"
  ingress.2214680975.to_port:            "" => "80"
  ingress.2617001939.cidr_blocks.#:      "" => "1"
  ingress.2617001939.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.2617001939.from_port:          "" => "443"
  ingress.2617001939.ipv6_cidr_blocks.#: "" => "0"
  ingress.2617001939.protocol:           "" => "tcp"
  ingress.2617001939.security_groups.#:  "" => "0"
  ingress.2617001939.self:               "" => "false"
  ingress.2617001939.to_port:            "" => "443"
  ingress.3482902040.cidr_blocks.#:      "" => "1"
  ingress.3482902040.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.3482902040.from_port:          "" => "8500"
  ingress.3482902040.ipv6_cidr_blocks.#: "" => "0"
  ingress.3482902040.protocol:           "" => "tcp"
  ingress.3482902040.security_groups.#:  "" => "0"
  ingress.3482902040.self:               "" => "false"
  ingress.3482902040.to_port:            "" => "8500"
  name:                                  "" => "mantl-ui"
  owner_id:                              "" => "<computed>"
  tags.%:                                "" => "1"
  tags.KubernetesCluster:                "" => "mantl"
  vpc_id:                                "" => "vpc-73d0a415"
module.security-groups.aws_security_group.control: Creating...
  description:                           "" => "Allow inbound traffic for control nodes"
  egress.#:                              "" => "<computed>"
  ingress.#:                             "" => "6"
  ingress.137880784.cidr_blocks.#:       "" => "1"
  ingress.137880784.cidr_blocks.0:       "" => "0.0.0.0/0"
  ingress.137880784.from_port:           "" => "5050"
  ingress.137880784.ipv6_cidr_blocks.#:  "" => "0"
  ingress.137880784.protocol:            "" => "tcp"
  ingress.137880784.security_groups.#:   "" => "0"
  ingress.137880784.self:                "" => "false"
  ingress.137880784.to_port:             "" => "5050"
  ingress.1799340084.cidr_blocks.#:      "" => "1"
  ingress.1799340084.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.1799340084.from_port:          "" => "-1"
  ingress.1799340084.ipv6_cidr_blocks.#: "" => "0"
  ingress.1799340084.protocol:           "" => "icmp"
  ingress.1799340084.security_groups.#:  "" => "0"
  ingress.1799340084.self:               "" => "false"
  ingress.1799340084.to_port:            "" => "-1"
  ingress.2541437006.cidr_blocks.#:      "" => "1"
  ingress.2541437006.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.2541437006.from_port:          "" => "22"
  ingress.2541437006.ipv6_cidr_blocks.#: "" => "0"
  ingress.2541437006.protocol:           "" => "tcp"
  ingress.2541437006.security_groups.#:  "" => "0"
  ingress.2541437006.self:               "" => "false"
  ingress.2541437006.to_port:            "" => "22"
  ingress.3482902040.cidr_blocks.#:      "" => "1"
  ingress.3482902040.cidr_blocks.0:      "" => "0.0.0.0/0"
  ingress.3482902040.from_port:          "" => "8500"
  ingress.3482902040.ipv6_cidr_blocks.#: "" => "0"
  ingress.3482902040.protocol:           "" => "tcp"
  ingress.3482902040.security_groups.#:  "" => "0"
  ingress.3482902040.self:               "" => "false"
  ingress.3482902040.to_port:            "" => "8500"
  ingress.516175195.cidr_blocks.#:       "" => "1"
  ingress.516175195.cidr_blocks.0:       "" => "0.0.0.0/0"
  ingress.516175195.from_port:           "" => "8080"
  ingress.516175195.ipv6_cidr_blocks.#:  "" => "0"
  ingress.516175195.protocol:            "" => "tcp"
  ingress.516175195.security_groups.#:   "" => "0"
  ingress.516175195.self:                "" => "false"
  ingress.516175195.to_port:             "" => "8080"
  ingress.871967094.cidr_blocks.#:       "" => "1"
  ingress.871967094.cidr_blocks.0:       "" => "0.0.0.0/0"
  ingress.871967094.from_port:           "" => "4400"
  ingress.871967094.ipv6_cidr_blocks.#:  "" => "0"
  ingress.871967094.protocol:            "" => "tcp"
  ingress.871967094.security_groups.#:   "" => "0"
  ingress.871967094.self:                "" => "false"
  ingress.871967094.to_port:             "" => "4400"
  name:                                  "" => "mantl-control"
  owner_id:                              "" => "<computed>"
  tags.%:                                "" => "1"
  tags.KubernetesCluster:                "" => "mantl"
  vpc_id:                                "" => "vpc-73d0a415"
module.vpc.aws_subnet.main.2: Creation complete (ID: subnet-357a356e)
module.vpc.aws_subnet.main.0: Creation complete (ID: subnet-4c09d304)
module.vpc.aws_internet_gateway.main: Creation complete (ID: igw-dc4901bb)
module.vpc.aws_route_table.main: Creating...
  route.#:                                   "" => "1"
  route.655312425.cidr_block:                "" => "0.0.0.0/0"
  route.655312425.egress_only_gateway_id:    "" => ""
  route.655312425.gateway_id:                "" => "igw-dc4901bb"
  route.655312425.instance_id:               "" => ""
  route.655312425.ipv6_cidr_block:           "" => ""
  route.655312425.nat_gateway_id:            "" => ""
  route.655312425.network_interface_id:      "" => ""
  route.655312425.vpc_peering_connection_id: "" => ""
  tags.%:                                    "" => "2"
  tags.KubernetesCluster:                    "" => "mantl"
  tags.Name:                                 "" => "mantl"
  vpc_id:                                    "" => "vpc-73d0a415"
module.vpc.aws_subnet.main.1: Creation complete (ID: subnet-3e7cf958)
module.security-groups.aws_security_group.control: Creation complete (ID: sg-0b72a376)
module.security-groups.aws_security_group.ui: Creation complete (ID: sg-2a74a557)
aws_instance.control_node: Creating...
  ami:                                       "" => "ami-d2c924b2"
  associate_public_ip_address:               "" => "true"
  availability_zone:                         "" => "<computed>"
  ebs_block_device.#:                        "" => "<computed>"
  ephemeral_block_device.#:                  "" => "<computed>"
  iam_instance_profile:                      "" => "mantl-control-profile"
  instance_state:                            "" => "<computed>"
  instance_type:                             "" => "m3.medium"
  ipv6_address_count:                        "" => "<computed>"
  ipv6_addresses.#:                          "" => "<computed>"
  key_name:                                  "" => "key-mantl"
  network_interface.#:                       "" => "<computed>"
  network_interface_id:                      "" => "<computed>"
  placement_group:                           "" => "<computed>"
  primary_network_interface_id:              "" => "<computed>"
  private_dns:                               "" => "<computed>"
  private_ip:                                "" => "<computed>"
  public_dns:                                "" => "<computed>"
  public_ip:                                 "" => "<computed>"
  root_block_device.#:                       "" => "1"
  root_block_device.0.delete_on_termination: "" => "true"
  root_block_device.0.iops:                  "" => "<computed>"
  root_block_device.0.volume_size:           "" => "20"
  root_block_device.0.volume_type:           "" => "gp2"
  security_groups.#:                         "" => "<computed>"
  source_dest_check:                         "" => "true"
  subnet_id:                                 "" => "subnet-4c09d304"
  tags.%:                                    "" => "5"
  tags.KubernetesCluster:                    "" => "mantl"
  tags.Name:                                 "" => "mantl-control-01"
  tags.dc:                                   "" => "aws-us-west-2"
  tags.role:                                 "" => "control"
  tags.sshUser:                              "" => "centos"
  tenancy:                                   "" => "<computed>"
  volume_tags.%:                             "" => "<computed>"
  vpc_security_group_ids.#:                  "" => "3"
  vpc_security_group_ids.1350767941:         "" => "sg-2a74a557"
  vpc_security_group_ids.2907817429:         "" => "sg-e076a79d"
  vpc_security_group_ids.3987919779:         "" => "sg-0b72a376"
module.vpc.aws_route_table.main: Creation complete (ID: rtb-b59d42cc)
module.vpc.aws_route_table_association.main.2: Creating...
  route_table_id: "" => "rtb-b59d42cc"
  subnet_id:      "" => "subnet-357a356e"
module.vpc.aws_route_table_association.main.1: Creating...
  route_table_id: "" => "rtb-b59d42cc"
  subnet_id:      "" => "subnet-3e7cf958"
module.vpc.aws_main_route_table_association.main: Creating...
  original_route_table_id: "" => "<computed>"
  route_table_id:          "" => "rtb-b59d42cc"
  vpc_id:                  "" => "vpc-73d0a415"
module.vpc.aws_route_table_association.main.0: Creating...
  route_table_id: "" => "rtb-b59d42cc"
  subnet_id:      "" => "subnet-4c09d304"
module.vpc.aws_route_table_association.main.2: Creation complete (ID: rtbassoc-a15f30d9)
module.vpc.aws_route_table_association.main.1: Creation complete (ID: rtbassoc-a35e31db)
module.vpc.aws_route_table_association.main.0: Creation complete (ID: rtbassoc-c4402fbc)
module.vpc.aws_main_route_table_association.main: Creation complete (ID: rtbassoc-795c3301)
aws_instance.control_node: Still creating... (10s elapsed)
aws_instance.control_node: Still creating... (20s elapsed)
aws_instance.control_node: Creation complete (ID: i-0a1e50f30f0db0441)
module.route53.aws_route53_record.dns-control-group: Creating...
  fqdn:               "" => "<computed>"
  name:               "" => "control.dev.hongqi.com"
  records.#:          "" => "1"
  records.2371075776: "" => "35.162.199.149"
  ttl:                "" => "60"
  type:               "" => "A"
  zone_id:            "" => "Z15OHQVEEQ76RR"
module.route53.aws_route53_record.dns-control: Creating...
  fqdn:               "" => "<computed>"
  name:               "" => "mantl-control-01.node.hongqi.com"
  records.#:          "" => "1"
  records.2371075776: "" => "35.162.199.149"
  ttl:                "" => "60"
  type:               "" => "A"
  zone_id:            "" => "Z15OHQVEEQ76RR"
module.route53.aws_route53_record.dns-control: Still creating... (10s elapsed)
module.route53.aws_route53_record.dns-control-group: Still creating... (10s elapsed)
module.route53.aws_route53_record.dns-control-group: Still creating... (20s elapsed)
module.route53.aws_route53_record.dns-control: Still creating... (20s elapsed)
module.route53.aws_route53_record.dns-control-group: Still creating... (30s elapsed)
module.route53.aws_route53_record.dns-control: Still creating... (30s elapsed)
module.route53.aws_route53_record.dns-control-group: Still creating... (40s elapsed)
module.route53.aws_route53_record.dns-control: Still creating... (40s elapsed)
module.route53.aws_route53_record.dns-control-group: Creation complete (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A)
module.route53.aws_route53_record.dns-control: Still creating... (50s elapsed)
module.route53.aws_route53_record.dns-control: Creation complete (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A)

Apply complete! Resources: 19 added, 0 changed, 0 destroyed.

The state of your infrastructure has been saved to the path
below. This state is required to modify and destroy your
infrastructure, so keep it safe. To inspect the complete state
use the `terraform show` command.

State path: 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform destroy
Do you really want to destroy?
  Terraform will delete all your managed infrastructure.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: y

Destroy cancelled.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ terraform destroy
Do you really want to destroy?
  Terraform will delete all your managed infrastructure.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes

aws_key_pair.deployer: Refreshing state... (ID: key-mantl)
aws_vpc.main: Refreshing state... (ID: vpc-73d0a415)
aws_iam_role.control_role: Refreshing state... (ID: mantl-control-role)
aws_iam_role_policy.control_policy: Refreshing state... (ID: mantl-control-role:mantl-control-policy)
aws_iam_instance_profile.control_profile: Refreshing state... (ID: mantl-control-profile)
aws_subnet.main.1: Refreshing state... (ID: subnet-3e7cf958)
aws_subnet.main.0: Refreshing state... (ID: subnet-4c09d304)
aws_subnet.main.2: Refreshing state... (ID: subnet-357a356e)
aws_internet_gateway.main: Refreshing state... (ID: igw-dc4901bb)
aws_security_group.ui: Refreshing state... (ID: sg-2a74a557)
aws_security_group.control: Refreshing state... (ID: sg-0b72a376)
aws_route_table.main: Refreshing state... (ID: rtb-b59d42cc)
aws_instance.control_node: Refreshing state... (ID: i-0a1e50f30f0db0441)
aws_route53_record.dns-control-group: Refreshing state... (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A)
aws_route53_record.dns-control: Refreshing state... (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A)
aws_main_route_table_association.main: Refreshing state... (ID: rtbassoc-795c3301)
aws_route_table_association.main.0: Refreshing state... (ID: rtbassoc-c4402fbc)
aws_route_table_association.main.2: Refreshing state... (ID: rtbassoc-a15f30d9)
aws_route_table_association.main.1: Refreshing state... (ID: rtbassoc-a35e31db)
module.iam-profiles.aws_iam_role_policy.control_policy: Destroying... (ID: mantl-control-role:mantl-control-policy)
module.route53.aws_route53_record.dns-control: Destroying... (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A)
module.route53.aws_route53_record.dns-control-group: Destroying... (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A)
module.vpc.aws_main_route_table_association.main: Destroying... (ID: rtbassoc-795c3301)
module.vpc.aws_route_table_association.main.2: Destroying... (ID: rtbassoc-a15f30d9)
module.vpc.aws_route_table_association.main.1: Destroying... (ID: rtbassoc-a35e31db)
module.vpc.aws_route_table_association.main.0: Destroying... (ID: rtbassoc-c4402fbc)
module.iam-profiles.aws_iam_role_policy.control_policy: Destruction complete
module.vpc.aws_route_table_association.main.0: Destruction complete
module.vpc.aws_route_table_association.main.1: Destruction complete
module.vpc.aws_route_table_association.main.2: Destruction complete
module.vpc.aws_main_route_table_association.main: Destruction complete
module.vpc.aws_route_table.main: Destroying... (ID: rtb-b59d42cc)
module.route53.aws_route53_record.dns-control-group: Still destroying... (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A, 10s elapsed)
module.route53.aws_route53_record.dns-control: Still destroying... (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A, 10s elapsed)
module.vpc.aws_route_table.main: Destruction complete
module.vpc.aws_internet_gateway.main: Destroying... (ID: igw-dc4901bb)
module.route53.aws_route53_record.dns-control: Still destroying... (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A, 20s elapsed)
module.route53.aws_route53_record.dns-control-group: Still destroying... (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A, 20s elapsed)
module.vpc.aws_internet_gateway.main: Still destroying... (ID: igw-dc4901bb, 10s elapsed)
module.route53.aws_route53_record.dns-control: Still destroying... (ID: Z15OHQVEEQ76RR_mantl-control-01.node.hongqi.com._A, 30s elapsed)
module.route53.aws_route53_record.dns-control-group: Still destroying... (ID: Z15OHQVEEQ76RR_control.dev.hongqi.com._A, 30s elapsed)
module.vpc.aws_internet_gateway.main: Still destroying... (ID: igw-dc4901bb, 20s elapsed)
module.route53.aws_route53_record.dns-control: Destruction complete
module.route53.aws_route53_record.dns-control-group: Destruction complete
aws_instance.control_node: Destroying... (ID: i-0a1e50f30f0db0441)
module.vpc.aws_internet_gateway.main: Still destroying... (ID: igw-dc4901bb, 30s elapsed)
aws_instance.control_node: Still destroying... (ID: i-0a1e50f30f0db0441, 10s elapsed)
module.vpc.aws_internet_gateway.main: Still destroying... (ID: igw-dc4901bb, 40s elapsed)
aws_instance.control_node: Still destroying... (ID: i-0a1e50f30f0db0441, 20s elapsed)
module.vpc.aws_internet_gateway.main: Destruction complete
aws_instance.control_node: Still destroying... (ID: i-0a1e50f30f0db0441, 30s elapsed)
aws_instance.control_node: Destruction complete
module.security-groups.aws_security_group.control: Destroying... (ID: sg-0b72a376)
module.iam-profiles.aws_iam_instance_profile.control_profile: Destroying... (ID: mantl-control-profile)
module.security-groups.aws_security_group.ui: Destroying... (ID: sg-2a74a557)
module.vpc.aws_subnet.main.0: Destroying... (ID: subnet-4c09d304)
aws_key_pair.deployer: Destroying... (ID: key-mantl)
module.vpc.aws_subnet.main.1: Destroying... (ID: subnet-3e7cf958)
module.vpc.aws_subnet.main.2: Destroying... (ID: subnet-357a356e)
aws_key_pair.deployer: Destruction complete
module.vpc.aws_subnet.main.1: Destruction complete
module.vpc.aws_subnet.main.2: Destruction complete
module.vpc.aws_subnet.main.0: Destruction complete
module.security-groups.aws_security_group.control: Destruction complete
module.iam-profiles.aws_iam_instance_profile.control_profile: Destruction complete
module.iam-profiles.aws_iam_role.control_role: Destroying... (ID: mantl-control-role)
module.security-groups.aws_security_group.ui: Destruction complete
module.vpc.aws_vpc.main: Destroying... (ID: vpc-73d0a415)
module.iam-profiles.aws_iam_role.control_role: Destruction complete
module.vpc.aws_vpc.main: Destruction complete

Destroy complete! Resources: 19 destroyed.
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/vpc/
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/vpc/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/instance/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ cd terraform/aws
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform/terraform/aws$ fg worker
./aws.tf:129:resource "aws_ebs_volume" "mi-worker-lvm" {
./aws.tf:136:    Name = "${var.short_name}-worker-lvm-${format("%02d", count.index+1)}"
./aws.tf:141:resource "aws_instance" "mi-worker-nodes" {
./aws.tf:147:  vpc_security_group_ids = ["${aws_security_group.worker.id}",
./aws.tf:165:    Name = "${var.short_name}-worker-${format(var.worker_count_format, count.index+1)}"
./aws.tf:167:    role = "worker"
./aws.tf:173:resource "aws_volume_attachment" "mi-worker-nodes-lvm-attachment" {
./aws.tf:176:  instance_id = "${element(aws_instance.mi-worker-nodes.*.id, count.index)}"
./aws.tf:177:  volume_id = "${element(aws_ebs_volume.mi-worker-lvm.*.id, count.index)}"
./aws.tf:199:  vpc_security_group_ids = ["${aws_security_group.worker.id}",
./aws.tf:337:resource "aws_security_group" "worker" {
./aws.tf:338:  name = "${var.short_name}-worker"
./aws.tf:339:  description = "Allow inbound traffic for worker nodes"
./aws.tf:472:  value = "${aws_security_group.worker.id}"
./aws.tf:492:#  value = "${join(",", aws_instance.mi-worker-nodes.*.public_ip)}"
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform/terraform/aws$ fg kube
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform/terraform/aws$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform/terraform/aws$ fg edge
./aws.tf:233:resource "aws_ebs_volume" "mi-edge-lvm" {
./aws.tf:240:    Name = "${var.short_name}-edge-lvm-${format("%02d", count.index+1)}"
./aws.tf:245:resource "aws_instance" "mi-edge-nodes" {
./aws.tf:251:  vpc_security_group_ids = ["${aws_security_group.edge.id}",
./aws.tf:268:    Name = "${var.short_name}-edge-${format("%02d", count.index+1)}"
./aws.tf:270:    role = "edge"
./aws.tf:276:resource "aws_volume_attachment" "mi-edge-nodes-lvm-attachment" {
./aws.tf:279:  instance_id = "${element(aws_instance.mi-edge-nodes.*.id, count.index)}"
./aws.tf:280:  volume_id = "${element(aws_ebs_volume.mi-edge-lvm.*.id, count.index)}"
./aws.tf:427:resource "aws_security_group" "edge" {
./aws.tf:428:  name = "${var.short_name}-edge"
./aws.tf:429:  description = "Allow inbound traffic for edge routing"
./aws.tf:500:#  value = "${join(",", aws_instance.mi-edge-nodes.*.public_ip)}"
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform/terraform/aws$ cd ../
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform/terraform$ cd ..
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim terraform/aws/iam/main.tf 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ vim aws.tf 

variable "datacenter" {default = "aws-us-west-2"}
variable "region" {default = "us-west-2"}
variable "short_name" {default = "mantl"}
variable "long_name" {default = "mantl"}
variable "ssh_username" {default = "centos"}
variable "dns_subdomain" { default = ".dev" }
variable "dns_domain" { default = "hongqi.com." }
variable "dns_zone_id" { default = "Z15OHQVEEQ76RR" }
variable "control_type" { default = "m3.medium" }
variable "role" { default = "control"}
variable "count_format" {default = "%02d"}
variable "ebs_volume_size" {default = "20"} # size is in gigabytes
variable "ebs_volume_type" {default = "gp2"}
provider "aws" {
  region = "${var.region}"
}

module "vpc" {
  source ="./terraform/aws/vpc"
  availability_zones = "${var.availability_zones}"
  short_name = "${var.short_name}"
  long_name = "${var.long_name}"
  region = "${var.region}"
}
variable "ssh_key" {default = "~/.ssh/id_rsa.pub"}

resource "aws_key_pair" "deployer" {
  key_name = "key-${var.short_name}"
  public_key = "${file(var.ssh_key)}"
}

module "security-groups" {
  source = "./terraform/aws/security_groups"
  short_name = "${var.short_name}"
  vpc_id = "${module.vpc.vpc_id}"
}

module "iam-profiles" {
  source = "./terraform/aws/iam"
  short_name = "${var.short_name}"
}

resource "aws_instance" "control_node" {
  ami = "${lookup(var.amis, var.region)}"
  instance_type = "${var.control_type}"
  count = "${var.control_count}"
  vpc_security_group_ids = [ "${split(",", "${module.vpc.default_security_group},${module.security-groups.ui_security_group},${module.security-groups.control_security_group}")}"]
  key_name = "${aws_key_pair.deployer.id}"
  associate_public_ip_address = true
  subnet_id = "${element(split(",", "${module.vpc.subnet_ids}"), count.index)}"
  iam_instance_profile = "${module.iam-profiles.control_iam_instance_profile}"
  root_block_device {
-- INSERT --
  [Restored Sep 30, 2017, 2:06:12 PM]
Last login: Sat Sep 30 14:06:11 on ttys000
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ 
hongqizhang@hongqis-MacBook-Pro:~/testbed/terraform$ cd 
hongqizhang@hongqis-MacBook-Pro:~$ ls
Applications			Music				kubernetes			testbed
Desktop				Pictures			mantl				untitled folder
Documents			Public				mytest				workspace
Downloads			VirtualBox VMs			onepagedemo
Library				cloudtestbed			snappass
Movies				docker-machine			snappass-nginx-blog-post
hongqizhang@hongqis-MacBook-Pro:~$ cd mytest/
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ls
ansible
hongqizhang@hongqis-MacBook-Pro:~/mytest$ touch jenkinsparse
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ touch myjson
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ jq "." myjson 
parse error: Invalid string: control characters from U+0000 through U+001F must be escaped at line 7, column 3
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ jq "." myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ jq "." myjson '.' myjson 
Input error: Is a directory
parse error: Invalid string: control characters from U+0000 through U+001F must be escaped at line 17, column 1
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ jq "." myjson 
{
  "ref": "/ref/master",
  "commit_head": {
    "added": [],
    "removed": [],
    "modified": [
      "yourdir"
    ]
  }
}
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ chmod +x jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
mydir,yourdir
jq: error: syntax error, unexpected '$', expecting FORMAT or QQSTRING_START (Unix shell quoting issues?) at <top-level>, line 1:
.commit_head.$[]             
jq: 1 compile error
./jenkinsparse: line 9: contains: command not found
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
./jenkinsparse: line 9: syntax error in conditional expression: unexpected token `)'
./jenkinsparse: line 9: syntax error near `;'
./jenkinsparse: line 9: `    if [[ "${str}" ==  "${dir}"* ); then'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
mydir,yourdir
jq: error: syntax error, unexpected '$', expecting FORMAT or QQSTRING_START (Unix shell quoting issues?) at <top-level>, line 1:
.commit_head.$[]             
jq: 1 compile error
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
mydir,yourdir
jq: error: syntax error, unexpected '$', expecting FORMAT or QQSTRING_START (Unix shell quoting issues?) at <top-level>, line 1:
.commit_head.$[]             
jq: 1 compile error
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ jq ".commit_head" myjson 
{
  "added": [],
  "removed": [],
  "modified": [
    "yourdir"
  ]
}
hongqizhang@hongqis-MacBook-Pro:~/mytest$ var=yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ jq ".commit_head.yourdir[]" myjson 
jq: error (at myjson:11): Cannot iterate over null (null)
hongqizhang@hongqis-MacBook-Pro:~/mytest$ jq ".commit_head.modified[]" myjson 
"yourdir"
hongqizhang@hongqis-MacBook-Pro:~/mytest$ var=modified
hongqizhang@hongqis-MacBook-Pro:~/mytest$ jq ".commit_head.${var}[]" myjson 
"yourdir"
hongqizhang@hongqis-MacBook-Pro:~/mytest$ jq ".commit_head.${var}[]" myjson :q
"yourdir"
jq: error: Could not open file :q: No such file or directory
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
mydir,yourdir
jq: error: syntax error, unexpected '[', expecting FORMAT or QQSTRING_START (Unix shell quoting issues?) at <top-level>, line 1:
.commit_head.[]             
jq: 1 compile error
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
mydir,yourdir
jq: error: syntax error, unexpected '[', expecting FORMAT or QQSTRING_START (Unix shell quoting issues?) at <top-level>, line 1:
.commit_head.[]             
jq: 1 compile error
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
mydir,yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
mydir
yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
ver=jq
mydir
yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
ver=jq
mydir
yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ jq ".ref" myjson 
"/ref/master"
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ jq ".ref" myjson 
"/ref/master"
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
ver=jq
mydir
yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
ver="/ref/master"
mydir
yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
ver="/ref/master"
mydir
yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
ver="/ref/master"
mydir
yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
ver="/ref/master"
mydir
yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
ver="/ref/master"
added modified removed
mydir
ram=added
result=
ram=modified
result="yourdir"
ram=removed
result=
yourdir
ram=added
result=
ram=modified
result="yourdir"
ram=removed
result=
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
ver="/ref/master"
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
ver="/ref/master"
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir/myfile" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir/myfile" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is right
ver="/ref/master"
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir/myfile" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir/myfile" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is right
ver="/ref/master"
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir/myfile" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir/myfile" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is right
ver="/ref/master"
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir/myfile" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir/myfile" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is right
ver="/ref/master"
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir/myfile" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir/myfile" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is right
ver="/ref/master"
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir/myfile" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir/myfile" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
result=this is my word contains this
this is right
ver="/ref/master"
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir/myfile" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir/myfile" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
./jenkinsparse: line 2: is: command not found

result= contains this
ver="/ref/master"
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir/myfile" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir/myfile" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ :q
-bash: :q: command not found
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
./jenkinsparse: line 2: is: command not found

result= contains this
ver="/ref/master"
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir/myfile" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir/myfile" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir/myfile" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir/myfile" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
./jenkinsparse: line 15: unexpected EOF while looking for matching `"'
./jenkinsparse: line 32: syntax error: unexpected end of file
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=//ref/master/
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result="yourdir/myfile" contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result="yourdir/myfile" contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=//ref/master/
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result=/yourdir/myfile/ contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result=/yourdir/myfile/ contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=//ref/master/
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result=/yourdir/myfile/ contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result=/yourdir/myfile/ contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=/ref/master
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result=/yourdir/myfile/ contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result=/yourdir/myfile/ contains yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=/ref/master
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result=yourdir/myfile contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result=yourdir/myfile contains yourdir
this is right
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=/ref/master
added modified removed
mydir
ram=added
result= contains mydir
ram=modified
result=yourdir/myfile contains mydir
ram=removed
result= contains mydir
yourdir
ram=added
result= contains yourdir
ram=modified
result=yourdir/myfile contains yourdir
I will build yourdir
ram=removed
result= contains yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=/ref/master
added modified removed
mydir
ram=added
ram=modified
ram=removed
yourdir
ram=added
ram=modified
I will build yourdir
ram=removed
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=/ref/master
added modified removed
mydir
ram=added
I will build mydir
ram=modified
ram=removed
yourdir
ram=added
ram=modified
I will build yourdir
ram=removed
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=/ref/master
added modified removed
mydir
ram=added
I will build mydir
ram=modified
ram=removed
yourdir
ram=added
ram=modified
I will build yourdir
ram=removed
hisdir
ram=added
ram=modified
ram=removed
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=/ref/master
added modified removed
mydir
ram=added
I will build mydir
ram=modified
ram=removed
yourdir
ram=added
ram=modified
I will build yourdir
ram=removed
hisdir
ram=added
ram=modified
ram=removed
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=/ref/master
added modified removed
mydir
ram=added
I will build mydir
yourdir
ram=added
ram=modified
I will build yourdir
hisdir
ram=added
ram=modified
ram=removed
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ls
ansible		jenkinsparse	myjson
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ls
ansible		jenkinsparse	myjson
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ls
ansible		jenkinsparse	myjson
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=/ref/master
added modified removed
mydir
ram=added
I will build mydir
yourdir
ram=added
ram=modified
I will build yourdir
hisdir
ram=added
ram=modified
ram=removed
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
rm=/ref/master
added modified removed
I will build mydir
I will build yourdir
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
this is my word
result=this is my word contains this
this is right
ver="/ref/master"
version is /ref/master
added modified removed
I will build mydir
I will build yourdir
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
ver="/ref/master"
version is /ref/master
added modified removed
I will build mydir
I will build yourdir
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
added modified removed
I will build mydir
I will build yourdir
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I will build mydir
I will build yourdir
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I will build mydir
I will build yourdir
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
mydir/sd
I will build mydir
mydir/sd
yourdir/myfile hisdir/rest mydir/afaf/afa
I will build yourdir
mydir/sd
yourdir/myfile hisdir/rest mydir/afaf/afa
hisdir/add mydir/rst
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master

yourdir/myfile hisdir/rest mydir/afaf/afa
hisdir/add mydir/rst

yourdir/myfile hisdir/rest mydir/afaf/afa
I will build yourdir

yourdir/myfile hisdir/rest mydir/afaf/afa
hisdir/add mydir/rst
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[ yourdir/myfile, hisdir/rest, mydir/afaf/afa ]
[ "hisdir/add", "mydir/rst" ]
[ hisdir/add, mydir/rst ]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[ yourdir/myfile, hisdir/rest, mydir/afaf/afa ]
[ "hisdir/add", "mydir/rst" ]
[ hisdir/add, mydir/rst ]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[ yourdir/myfile, hisdir/rest, mydir/afaf/afa ]
[ "hisdir/add", "mydir/rst" ]
[ hisdir/add, mydir/rst ]
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
"yourdir/myfile",
"hisdir/rest",
"mydir/afaf/afa"
]
[ "hisdir/add", "mydir/rst" ]
[
"hisdir/add",
"mydir/rst"
]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
"yourdir/myfile",
"hisdir/rest",
"mydir/afaf/afa"
]
[ "hisdir/add", "mydir/rst" ]
[
"hisdir/add",
"mydir/rst"
]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
"yourdir/myfile",
"hisdir/rest",
"mydir/afaf/afa"
]
[ "hisdir/add", "mydir/rst" ]
[
"hisdir/add",
"mydir/rst"
]
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
[]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
[
"yourdir/myfile",
yourdir/myfile,
"hisdir/rest",
hisdir/rest,
"mydir/afaf/afa"
mydir/afaf/afa
I will build mydir
[ "hisdir/add", "mydir/rst" ]
[
[
"hisdir/add",
hisdir/add,
"mydir/rst"
mydir/rst
I will build mydir
[]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
[
"yourdir/myfile",
yourdir/myfile,
I will build yourdir
[ "hisdir/add", "mydir/rst" ]
[
[
"hisdir/add",
hisdir/add,
"mydir/rst"
mydir/rst
]
]
[]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
[
"yourdir/myfile",
yourdir/myfile,
"hisdir/rest",
hisdir/rest,
I will build hisdir
[ "hisdir/add", "mydir/rst" ]
[
[
"hisdir/add",
hisdir/add,
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
[]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
[
"yourdir/myfile",
yourdir/myfile,
"hisdir/rest",
hisdir/rest,
"mydir/afaf/afa"
mydir/afaf/afa
I will build mydir
[ "hisdir/add", "mydir/rst" ]
[
[
"hisdir/add",
hisdir/add,
"mydir/rst"
mydir/rst
I will build mydir
[]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
[
"yourdir/myfile",
yourdir/myfile,
I will build yourdir
[ "hisdir/add", "mydir/rst" ]
[
[
"hisdir/add",
hisdir/add,
"mydir/rst"
mydir/rst
]
]
[]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
[
"yourdir/myfile",
yourdir/myfile,
"hisdir/rest",
hisdir/rest,
I will build hisdir
[ "hisdir/add", "mydir/rst" ]
[
[
"hisdir/add",
hisdir/add,
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
[]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
[
"yourdir/myfile",
yourdir/myfile,
"hisdir/rest",
hisdir/rest,
"mydir/afaf/afa"
mydir/afaf/afa
I will build mydir
[ "hisdir/add", "mydir/rst" ]
[
[
"hisdir/add",
hisdir/add,
"mydir/rst"
mydir/rst
I will build mydir
I am in first loop yourdir
[]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
[
"yourdir/myfile",
yourdir/myfile,
I will build yourdir
[ "hisdir/add", "mydir/rst" ]
[
[
"hisdir/add",
hisdir/add,
"mydir/rst"
mydir/rst
]
]
I am in first loop hisdir
[]
[]
[]
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
[
[
"yourdir/myfile",
yourdir/myfile,
"hisdir/rest",
hisdir/rest,
I will build hisdir
[ "hisdir/add", "mydir/rst" ]
[
[
"hisdir/add",
hisdir/add,
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[]
i am in third loop []
[]
I am in second loop ram=modified
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[
i am in third loop "yourdir/myfile",
yourdir/myfile,
i am in third loop "hisdir/rest",
hisdir/rest,
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa
I will build mydir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[
i am in third loop "hisdir/add",
hisdir/add,
i am in third loop "mydir/rst"
mydir/rst
I will build mydir
I am in first loop yourdir
I am in second loop ram=added
[]
i am in third loop []
[]
I am in second loop ram=modified
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[
i am in third loop "yourdir/myfile",
yourdir/myfile,
I will build yourdir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[
i am in third loop "hisdir/add",
hisdir/add,
i am in third loop "mydir/rst"
mydir/rst
i am in third loop ]
]
I am in first loop hisdir
I am in second loop ram=added
[]
i am in third loop []
[]
I am in second loop ram=modified
[ "yourdir/myfile", "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[
i am in third loop "yourdir/myfile",
yourdir/myfile,
i am in third loop "hisdir/rest",
hisdir/rest,
I will build hisdir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[
i am in third loop "hisdir/add",
hisdir/add,
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[]
i am in third loop []
[]
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[
i am in third loop "hisdir/rest",
hisdir/rest,
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa
I will build mydir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[
i am in third loop "hisdir/add",
hisdir/add,
i am in third loop "mydir/rst"
mydir/rst
I will build mydir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[]
i am in third loop []
[]
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[
i am in third loop "hisdir/rest",
hisdir/rest,
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa
I will build mydir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep build mylog 
I will build mydir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[]
i am in third loop []
[]
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[
i am in third loop "hisdir/rest",
hisdir/rest,
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa
I will build mydir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop hisdir
I am in second loop ram=added
[]
i am in third loop []
[]
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[
i am in third loop "hisdir/rest",
hisdir/rest,
I will build hisdir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep build my
grep: my: No such file or directory
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep build mylog 
I will build mydir
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim my
myjson  mylog   
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdirafaf", "mydir/afa" ]
i am in third loop [
[
i am in third loop "yourdirafaf",
yourdirafaf,
i am in third loop "mydir/afa"
mydir/afa
I will build mydir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop hisdir
I am in second loop ram=added
[ "yourdirafaf", "mydir/afa" ]
i am in third loop [
[
i am in third loop "yourdirafaf",
yourdirafaf,
i am in third loop "mydir/afa"
mydir/afa
i am in third loop ]
]
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[
i am in third loop "hisdir/rest",
hisdir/rest,
I will build hisdir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep build mylog 
I will build mydir
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep mylog 
^C
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep buid mylog 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[
i am in third loop "yourdir/afaf",
yourdir/afaf,
i am in third loop "mydir/afa"
mydir/afa
I will build mydir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[
i am in third loop "yourdir/afaf",
yourdir/afaf,
i am in third loop "mydir/afa"
mydir/afa
i am in third loop ]
]
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[
i am in third loop "hisdir/rest",
hisdir/rest,
I will build hisdir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[
i am in third loop "yourdir/afaf",
yourdir/afaf,
I will build yourdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[
i am in third loop "yourdir/afaf",
yourdir/afaf,
i am in third loop "mydir/afa"
mydir/afa
I will build mydir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[
i am in third loop "yourdir/afaf",
yourdir/afaf,
i am in third loop "mydir/afa"
mydir/afa
i am in third loop ]
]
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[
i am in third loop "hisdir/rest",
hisdir/rest,
I will build hisdir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep build mylog 
I will build mydir
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim mylog 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim mylog 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim mylog 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  
version is /ref/master
I am in first loop myourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs myourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs myourdir
i am in third loop "mydir/afa"
mydir/afa vs myourdir
i am in third loop ]
] vs myourdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs myourdir
i am in third loop "hisdir/rest",
hisdir/rest, vs myourdir
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa vs myourdir
i am in third loop ]
] vs myourdir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[ vs myourdir
i am in third loop "hisdir/add",
hisdir/add, vs myourdir
i am in third loop "mydir/rst"
mydir/rst vs myourdir
i am in third loop ]
] vs myourdir
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
./jenkinsparse: line 28: mydir: command not found
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
./jenkinsparse: line 28: hisdir: command not found
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
./jenkinsparse: line 28: yourdir: command not found
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]

hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  
version is /ref/master
I am in first loop myourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs myourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs myourdir
i am in third loop "mydir/afa"
mydir/afa vs myourdir
i am in third loop ]
] vs myourdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs myourdir
i am in third loop "hisdir/rest",
hisdir/rest, vs myourdir
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa vs myourdir
i am in third loop ]
] vs myourdir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[ vs myourdir
i am in third loop "hisdir/add",
hisdir/add, vs myourdir
i am in third loop "mydir/rst"
mydir/rst vs myourdir
i am in third loop ]
] vs myourdir
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
./jenkinsparse: line 28: image: command not found
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
./jenkinsparse: line 28: image: command not found
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
./jenkinsparse: line 28: image: command not found
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]

hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  
version is /ref/master
I am in first loop myourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs myourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs myourdir
i am in third loop "mydir/afa"
mydir/afa vs myourdir
i am in third loop ]
] vs myourdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs myourdir
i am in third loop "hisdir/rest",
hisdir/rest, vs myourdir
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa vs myourdir
i am in third loop ]
] vs myourdir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[ vs myourdir
i am in third loop "hisdir/add",
hisdir/add, vs myourdir
i am in third loop "mydir/rst"
mydir/rst vs myourdir
i am in third loop ]
] vs myourdir
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
./jenkinsparse: line 32: image: command not found
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
./jenkinsparse: line 32: image: command not found
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
./jenkinsparse: line 32: image: command not found
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
myourdirmydirhisdiryourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  
myourdirmydirhisdiryourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  
./jenkinsparse: line 5: myourdir: command not found
./jenkinsparse: line 5: mydir: command not found
./jenkinsparse: line 5: hisdir: command not found
./jenkinsparse: line 5: yourdir: command not found

hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  
myourdir mydir hisdir yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  
version is /ref/master

hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master

hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir,
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir,
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir,
i am in third loop "mydir/afa"
mydir/afa vs mydir,
i am in third loop ]
] vs mydir,
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs mydir,
i am in third loop "hisdir/rest",
hisdir/rest, vs mydir,
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa vs mydir,
i am in third loop ]
] vs mydir,
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[ vs mydir,
i am in third loop "hisdir/add",
hisdir/add, vs mydir,
i am in third loop "mydir/rst"
mydir/rst vs mydir,
i am in third loop ]
] vs mydir,
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
./jenkinsparse: line 28: image: command not found
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]

hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir,
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir,
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir,
i am in third loop "mydir/afa"
mydir/afa vs mydir,
i am in third loop ]
] vs mydir,
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs mydir,
i am in third loop "hisdir/rest",
hisdir/rest, vs mydir,
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa vs mydir,
i am in third loop ]
] vs mydir,
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[ vs mydir,
i am in third loop "hisdir/add",
hisdir/add, vs mydir,
i am in third loop "mydir/rst"
mydir/rst vs mydir,
i am in third loop ]
] vs mydir,
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
./jenkinsparse: line 28: image: command not found
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]

hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir,
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir,
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir,
i am in third loop "mydir/afa"
mydir/afa vs mydir,
i am in third loop ]
] vs mydir,
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs mydir,
i am in third loop "hisdir/rest",
hisdir/rest, vs mydir,
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa vs mydir,
i am in third loop ]
] vs mydir,
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[ vs mydir,
i am in third loop "hisdir/add",
hisdir/add, vs mydir,
i am in third loop "mydir/rst"
mydir/rst vs mydir,
i am in third loop ]
] vs mydir,
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep build mylog 
I will build yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir,
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir,
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir,
i am in third loop "mydir/afa"
mydir/afa vs mydir,
i am in third loop ]
] vs mydir,
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs mydir,
i am in third loop "hisdir/rest",
hisdir/rest, vs mydir,
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa vs mydir,
i am in third loop ]
] vs mydir,
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[ vs mydir,
i am in third loop "hisdir/add",
hisdir/add, vs mydir,
i am in third loop "mydir/rst"
mydir/rst vs mydir,
i am in third loop ]
] vs mydir,
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
mydir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
i am in third loop ]
] vs mydir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "hisdir/rest",
hisdir/rest, vs mydir
i am in third loop "mydir/afaf/afa"
mydir/afaf/afa vs mydir
I will build mydir
i am in third loop ]
] vs mydir
I am in second loop ram=removed
[ "hisdir/add", "mydir/rst" ]
i am in third loop [
[ vs mydir
i am in third loop "hisdir/add",
hisdir/add, vs mydir
i am in third loop "mydir/rst"
mydir/rst vs mydir
I will build mydir
i am in third loop ]
] vs mydir
mydir mydir mydir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep build mylog 
I will build mydir
I will build mydir
I will build mydir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep build mylog
I will build mydir
I will build mydir
I will build mydir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  >mylog
./jenkinsparse: line 30: syntax error in conditional expression: unexpected token `;'
./jenkinsparse: line 30: syntax error near `;'
./jenkinsparse: line 30: `         if [[ $flag != ""]]; then'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep build mylog
I will build mydir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep build mylog
I will build mydir
I will build yourdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse  >mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ grep build mylog
I will build mydir
I will build yourdir
I will build hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
mydir yourdir hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
./jenkinsparse: line 5: echo[]: command not found
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
[]
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
i = []
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
i = a,b
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
i = a
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
./jenkinsparse: line 3: b}: command not found
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
./jenkinsparse: line 3: b]: command not found
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
./jenkinsparse: line 3: b]: command not found
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
a b
a
i = a
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
a b
a
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse 
a b
./jenkinsparse: line 5: empty: command not found

hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ cp jenkinsparse jenkinsparse.py
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
-bash: ./jenkinsparse.py: /bin/python: bad interpreter: No such file or directory
hongqizhang@hongqis-MacBook-Pro:~/mytest$ command -v python
/usr/bin/python
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
{u'commit_head': {u'added': [u'yourdir/afaf', u'mydir/afa'],
                  u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
                  u'removed': [u'hisdir/add', u'mydir/rst']},
 u'ref': u'/ref/master'}
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
mydir yourdir hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
  File "./jenkinsparse.py", line 24
    for dir in $dirs; do
               ^
SyntaxError: invalid syntax
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
  File "./jenkinsparse.py", line 25
    pprint(echo I am in first loop)
                ^
SyntaxError: invalid syntax
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
mydir yourdir hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
  File "./jenkinsparse.py", line 29
    result=data["commit_head][item]
                                  ^
SyntaxError: EOL while scanning string literal
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
  File "./jenkinsparse.py", line 30
    echo $result
         ^
SyntaxError: invalid syntax
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
  File "./jenkinsparse.py", line 31
    for var in $result; do
    ^
IndentationError: unexpected indent
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
  File "./jenkinsparse.py", line 31
    for var in $result:
    ^
IndentationError: unexpected indent
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
  File "./jenkinsparse.py", line 31
    for var in $result:
               ^
SyntaxError: invalid syntax
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
  File "./jenkinsparse.py", line 35
    if [[ $var == ${dir}* ]];then
          ^
SyntaxError: invalid syntax
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
  File "./jenkinsparse.py", line 35
    if [[ var == ${dir}* ]]:
                 ^
SyntaxError: invalid syntax
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
  File "./jenkinsparse.py", line 23
    return
SyntaxError: 'return' outside function
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
m
y
d
i
r
 
y
o
u
r
d
i
r
 
h
i
s
d
i
r
'echo I am in first loop'
'echo I am in second loop '
Traceback (most recent call last):
  File "./jenkinsparse.py", line 28, in <module>
    result=data["commit_head"][item]
KeyError: 'a'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim 
ansible/         jenkinsparse     jenkinsparse.py  myjson           mylog            
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
m
y
d
i
r
 
y
o
u
r
d
i
r
 
h
i
s
d
i
r
'echo I am in first loop'
'echo I am in second loop '
Traceback (most recent call last):
  File "./jenkinsparse.py", line 29, in <module>
    result=data["commit_head"][item]
KeyError: 'a'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
m
y
d
i
r
 
y
o
u
r
d
i
r
 
h
i
s
d
i
r
'echo I am in first loop'
'echo I am in second loop '
Traceback (most recent call last):
  File "./jenkinsparse.py", line 29, in <module>
    result=data["commit_head"][item]
KeyError: 'a'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
mydir yourdir hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
m
y
d
i
r
 
y
o
u
r
d
i
r
 
h
i
s
d
i
r
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
yourdir
hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
a
Traceback (most recent call last):
  File "./jenkinsparse.py", line 25, in <module>
    for var in result:
NameError: name 'result' is not defined
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
a
Traceback (most recent call last):
  File "./jenkinsparse.py", line 25, in <module>
    result=data["commit_head"][item]
KeyError: 'a'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
yourdir/afaf
mydir/afa
modified
hisdir/rest
mydir/afaf/afa
removed
hisdir/add
mydir/rst
yourdir
added
yourdir/afaf
mydir/afa
modified
hisdir/rest
mydir/afaf/afa
removed
hisdir/add
mydir/rst
hisdir
added
yourdir/afaf
mydir/afa
modified
hisdir/rest
mydir/afaf/afa
removed
hisdir/add
mydir/rst
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
yourdir/afaf
Traceback (most recent call last):
  File "./jenkinsparse.py", line 28, in <module>
    if var.contains(dir):
AttributeError: 'unicode' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ convert unicode to normal
hongqizhang@hongqis-MacBook-Pro:~/mytest$ 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
yourdir/afaf
Traceback (most recent call last):
  File "./jenkinsparse.py", line 28, in <module>
    if str(var).contains(dir):
AttributeError: 'str' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
yourdir/afaf
yourdir/afaf
Traceback (most recent call last):
  File "./jenkinsparse.py", line 29, in <module>
    if str(var).contains(dir):
AttributeError: 'str' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
yourdir/afaf
yourdir/afaf
mydir
Traceback (most recent call last):
  File "./jenkinsparse.py", line 30, in <module>
    if str(var).contains(dir):
AttributeError: 'str' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
[u'yourdir/afaf', u'mydir/afa']
yourdir/afaf
yourdir/afaf
mydir
Traceback (most recent call last):
  File "./jenkinsparse.py", line 31, in <module>
    if str(var).contains(dir):
AttributeError: 'str' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
[u'yourdir/afaf', u'mydir/afa']
yourdir/afaf
yourdir/afaf
mydir
Traceback (most recent call last):
  File "./jenkinsparse.py", line 32, in <module>
    if str(var).contains(dir):
AttributeError: 'str' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
[u'yourdir/afaf', u'mydir/afa']
yourdir/afaf
yourdir/afaf
mydir
Traceback (most recent call last):
  File "./jenkinsparse.py", line 32, in <module>
    if var.contains(dir):
AttributeError: 'unicode' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
Traceback (most recent call last):
  File "./jenkinsparse.py", line 26, in <module>
    print("resultypte:"+type(result) )
TypeError: cannot concatenate 'str' and 'type' objects
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
resultypte:
<type 'list'>
mydir
Traceback (most recent call last):
  File "./jenkinsparse.py", line 30, in <module>
    if var.contains(dir):
AttributeError: 'unicode' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
resultypte:
<type 'list'>
vartypedir:
<type 'unicode'>
Traceback (most recent call last):
  File "./jenkinsparse.py", line 31, in <module>
    if var.contains(dir):
AttributeError: 'unicode' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
u'/ref/master'
mydir
added
resultypte:
<type 'list'>
vartypedir:
<type 'str'>
Traceback (most recent call last):
  File "./jenkinsparse.py", line 31, in <module>
    if var.contains(dir):
AttributeError: 'unicode' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
'testtype'
<type 'str'>
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
'testtype'
<type 'str'>
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
vartypedir:
<type 'str'>
Traceback (most recent call last):
  File "./jenkinsparse.py", line 34, in <module>
    if var.contains(dir):
AttributeError: 'str' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
vartypedir:
<type 'str'>
Traceback (most recent call last):
  File "./jenkinsparse.py", line 34, in <module>
    if var.contains(dir):
AttributeError: 'str' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
vartypedir:
<type 'str'>
Traceback (most recent call last):
  File "./jenkinsparse.py", line 34, in <module>
    if var.contains(dir):
AttributeError: 'str' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
vartypedir:
<type 'str'>
Traceback (most recent call last):
  File "./jenkinsparse.py", line 34, in <module>
    if var.contains(dir):
AttributeError: 'str' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
<type 'str'>
Traceback (most recent call last):
  File "./jenkinsparse.py", line 33, in <module>
    if var.contains(dir):
AttributeError: 'str' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
<type 'str'>
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
mydir yourdir hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
<type 'str'>
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
<type 'str'>
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
<type 'str'>
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
0
<type 'str'>
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
-1
I find it!!
<type 'str'>
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
-1
<type 'str'>
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
-1
<type 'str'>
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
<type 'str'>
Traceback (most recent call last):
  File "./jenkinsparse.py", line 40, in <module>
    if var.contains(dir):
AttributeError: 'str' object has no attribute 'contains'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
-1
<type 'str'>
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
<type 'str'>
<type 'str'>
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
Traceback (most recent call last):
  File "./jenkinsparse.py", line 41, in <module>
    image=image.append(dir)
AttributeError: 'NoneType' object has no attribute 'append'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
-1
<type 'str'>
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
<type 'str'>
<type 'str'>
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
Traceback (most recent call last):
  File "./jenkinsparse.py", line 41, in <module>
    image=image.append(dir)
AttributeError: 'NoneType' object has no attribute 'append'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
-1
<type 'str'>
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
<type 'str'>
mydir
<type 'str'>
mydir
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
yourdir
Traceback (most recent call last):
  File "./jenkinsparse.py", line 42, in <module>
    image=image.append(dir)
AttributeError: 'NoneType' object has no attribute 'append'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
['thisisempty']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
['thisisempty', 'thismy']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
['thisisempty', '']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
[]
thisisempty
['thisisempty', '']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
[]
thisisempty
['thisisempty', '']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
[]
thisisempty
['thisisempty', '']
0
I find it!!
<type 'str'>
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
<type 'str'>
mydir
<type 'str'>
mydir
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
yourdir
Traceback (most recent call last):
  File "./jenkinsparse.py", line 49, in <module>
    image=image.append(dir)
AttributeError: 'NoneType' object has no attribute 'append'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
Traceback (most recent call last):
  File "./jenkinsparse.py", line 16, in <module>
    print(mylist)
NameError: name 'mylist' is not defined
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
Traceback (most recent call last):
  File "./jenkinsparse.py", line 16, in <module>
    print(mylist)
NameError: name 'mylist' is not defined
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
Traceback (most recent call last):
  File "./jenkinsparse.py", line 16, in <module>
    print(mylist)
NameError: name 'mylist' is not defined
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
[]
thisisempty
['thisisempty', '']
0
I find it!!
<type 'str'>
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
<type 'str'>
mydir
<type 'str'>
mydir
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
yourdir
Traceback (most recent call last):
  File "./jenkinsparse.py", line 49, in <module>
    image=image.append(dir)
AttributeError: 'NoneType' object has no attribute 'append'
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
[]
thisisempty
['thisisempty', '']
0
I find it!!
<type 'str'>
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
<type 'str'>
mydir
<type 'str'>
mydir
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
yourdir
hisdir
added
resultypte:
<type 'list'>
<type 'str'>
hisdir
<type 'str'>
hisdir
Traceback (most recent call last):
  File "./jenkinsparse.py", line 54, in <module>
    pprint(images)
NameError: name 'images' is not defined
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 

hongqizhang@hongqis-MacBook-Pro:~/mytest$ 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
[]
thisisempty
['thisisempty', '']
0
I find it!!
<type 'str'>
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
<type 'str'>
mydir
<type 'str'>
mydir
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
yourdir
hisdir
added
resultypte:
<type 'list'>
<type 'str'>
hisdir
<type 'str'>
hisdir
['mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
[]
thisisempty
['thisisempty', '']
0
I find it!!
<type 'str'>
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
<type 'str'>
mydir
<type 'str'>
mydir
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
yourdir
hisdir
added
resultypte:
<type 'list'>
<type 'str'>
hisdir
<type 'str'>
hisdir
['thisisempty', '', 'mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
u'/ref/master'
{u'added': [u'yourdir/afaf', u'mydir/afa'],
 u'modified': [u'hisdir/rest', u'mydir/afaf/afa'],
 u'removed': [u'hisdir/add', u'mydir/rst']}
[u'hisdir/rest', u'mydir/afaf/afa']
u'hisdir/rest'
'testtype'
<type 'str'>
mydir
added
resultypte:
<type 'list'>
<type 'str'>
mydir
<type 'str'>
mydir
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
yourdir
hisdir
added
resultypte:
<type 'list'>
<type 'str'>
hisdir
<type 'str'>
hisdir
['mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
mydir
added
resultypte:
<type 'list'>
<type 'str'>
mydir
<type 'str'>
mydir
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
yourdir
hisdir
added
resultypte:
<type 'list'>
<type 'str'>
hisdir
<type 'str'>
hisdir
['mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
mydir yourdir hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
mydir
added
resultypte:
<type 'list'>
<type 'str'>
mydir
<type 'str'>
mydir
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
yourdir
hisdir
added
resultypte:
<type 'list'>
<type 'str'>
hisdir
<type 'str'>
hisdir
['mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
mydir
added
resultypte:
<type 'list'>
<type 'str'>
mydir
<type 'str'>
mydir
yourdir
added
resultypte:
<type 'list'>
<type 'str'>
yourdir
hisdir
added
resultypte:
<type 'list'>
<type 'str'>
hisdir
<type 'str'>
hisdir
'final res:'
['mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
mydir
added
resultypte:
<type 'list'>
yourdir/afaf
mydir
mydir/afa
mydir
yourdir
added
resultypte:
<type 'list'>
yourdir/afaf
yourdir
hisdir
added
resultypte:
<type 'list'>
yourdir/afaf
hisdir
mydir/afa
hisdir
'final res:'
['mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
mydir
added
resultypte:
<type 'list'>
Traceback (most recent call last):
  File "./jenkinsparse.py", line 25, in <module>
    printf("compare %s vs %s\n",var,dir )
NameError: name 'printf' is not defined
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
  File "./jenkinsparse.py", line 25
    print("compare:\n") print(var);print(dir )
                            ^
SyntaxError: invalid syntax
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
mydir
added
resultypte:
<type 'list'>
compare:

yourdir/afaf
mydir
compare:

mydir/afa
mydir
yourdir
added
resultypte:
<type 'list'>
compare:

yourdir/afaf
yourdir
hisdir
added
resultypte:
<type 'list'>
compare:

yourdir/afaf
hisdir
compare:

mydir/afa
hisdir
'final res:'
['mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
hisdir
added
resultypte:
<type 'list'>
compare:

yourdir/afaf
hisdir
compare:

mydir/afa
hisdir
Traceback (most recent call last):
  File "./jenkinsparse.py", line 31, in <module>
    if flag != "":
NameError: name 'flag' is not defined
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
hisdir
added
resultypte:
<type 'list'>
compare:

yourdir/afaf
hisdir
compare:

mydir/afa
hisdir
modified
resultypte:
<type 'list'>
compare:

hisdir/rest
hisdir
'final res:'
['hisdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
mydir
added
resultypte:
<type 'list'>
compare:

yourdir/afaf
mydir
compare:

mydir/afa
mydir
yourdir
added
resultypte:
<type 'list'>
compare:

yourdir/afaf
yourdir
hisdir
added
resultypte:
<type 'list'>
compare:

yourdir/afaf
hisdir
compare:

mydir/afa
hisdir
'final res:'
['mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
mydir
added
resultypte:
<type 'list'>
compare:

yourdir/afaf
mydir
######
compare:

mydir/afa
mydir
######
I add sth!!!
yourdir
added
resultypte:
<type 'list'>
compare:

yourdir/afaf
yourdir
######
I add sth!!!
hisdir
added
resultypte:
<type 'list'>
compare:

yourdir/afaf
hisdir
######
compare:

mydir/afa
hisdir
######
'final res:'
['mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
first loop
mydir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
mydir
######
third loop:
compare:

mydir/afa
mydir
######
I add sth!!!
first loop
yourdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
yourdir
######
I add sth!!!
first loop
hisdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
hisdir
######
third loop:
compare:

mydir/afa
hisdir
######
'final res:'
['mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim myjson 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
first loop
mydir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
mydir
######
third loop:
compare:

mydir/afa
mydir
######
I add sth!!!
first loop
yourdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
yourdir
######
I add sth!!!
first loop
hisdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
hisdir
######
third loop:
compare:

mydir/afa
hisdir
######
'final res:'
['mydir', 'yourdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
first loop
mydir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
mydir
######
third loop:
compare:

mydir/afa
mydir
######
I add sth!!!
first loop
yourdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
yourdir
######
I add sth!!!
first loop
hisdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
hisdir
######
third loop:
compare:

mydir/afa
hisdir
######
second loop
modified
[u'hisdir/rest', u'mydir/afaf/afa']
third loop:
compare:

hisdir/rest
hisdir
######
I add sth!!!
'final res:'
['mydir', 'yourdir', 'hisdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
mydir yourdir hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
first loop
mydir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
mydir
######
third loop:
compare:

mydir/afa
mydir
######
I add sth!!!
first loop
yourdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
yourdir
######
I add sth!!!
first loop
hisdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
hisdir
######
third loop:
compare:

mydir/afa
hisdir
######
second loop
modified
[u'hisdir/rest', u'mydir/afaf/afa']
third loop:
compare:

hisdir/rest
hisdir
######
I add sth!!!
'final res:'
u'version:/ref/master'
['mydir', 'yourdir', 'hisdir']
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
first loop
mydir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
mydir
######
third loop:
compare:

mydir/afa
mydir
######
I add sth!!!
first loop
yourdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
yourdir
######
I add sth!!!
first loop
hisdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
hisdir
######
third loop:
compare:

mydir/afa
hisdir
######
second loop
modified
[u'hisdir/rest', u'mydir/afaf/afa']
third loop:
compare:

hisdir/rest
hisdir
######
I add sth!!!
'final res:'
u'version:/ref/master'
Traceback (most recent call last):
  File "./jenkinsparse.py", line 39, in <module>
    pprint("images:"+images)
TypeError: cannot concatenate 'str' and 'list' objects
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
first loop
mydir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
mydir
######
third loop:
compare:

mydir/afa
mydir
######
I add sth!!!
first loop
yourdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
yourdir
######
I add sth!!!
first loop
hisdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
hisdir
######
third loop:
compare:

mydir/afa
hisdir
######
second loop
modified
[u'hisdir/rest', u'mydir/afaf/afa']
third loop:
compare:

hisdir/rest
hisdir
######
I add sth!!!
'final res:'
u'version:/ref/master'
"images:['mydir', 'yourdir', 'hisdir']"
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse.py 
first loop
mydir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
mydir
######
third loop:
compare:

mydir/afa
mydir
######
I add sth!!!
first loop
yourdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
yourdir
######
I add sth!!!
first loop
hisdir
second loop
added
[u'yourdir/afaf', u'mydir/afa']
third loop:
compare:

yourdir/afaf
hisdir
######
third loop:
compare:

mydir/afa
hisdir
######
second loop
modified
[u'hisdir/rest', u'mydir/afaf/afa']
third loop:
compare:

hisdir/rest
hisdir
######
I add sth!!!
'final res:'
'version:/ref/master'
"images:['mydir', 'yourdir', 'hisdir']"
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse.py 
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse
version is /ref/master
I am in first loop mydir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs mydir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs mydir
i am in third loop "mydir/afa"
mydir/afa vs mydir
I will build mydir
I am in first loop yourdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs yourdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs yourdir
I will build yourdir
I am in first loop hisdir
I am in second loop ram=added
[ "yourdir/afaf", "mydir/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "yourdir/afaf",
yourdir/afaf, vs hisdir
i am in third loop "mydir/afa"
mydir/afa vs hisdir
i am in third loop ]
] vs hisdir
I am in second loop ram=modified
[ "hisdir/rest", "mydir/afaf/afa" ]
i am in third loop [
[ vs hisdir
i am in third loop "hisdir/rest",
hisdir/rest, vs hisdir
I will build hisdir
mydir yourdir hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse
version is /ref/master
I am in first loop mydir
[ vs mydir
yourdir/afaf, vs mydir
mydir/afa vs mydir
I will build mydir
I am in first loop yourdir
[ vs yourdir
yourdir/afaf, vs yourdir
I will build yourdir
I am in first loop hisdir
[ vs hisdir
yourdir/afaf, vs hisdir
mydir/afa vs hisdir
] vs hisdir
[ vs hisdir
hisdir/rest, vs hisdir
I will build hisdir
mydir yourdir hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ vim jenkinsparse
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ./jenkinsparse
version is /ref/master
[ vs mydir
yourdir/afaf, vs mydir
mydir/afa vs mydir
[ vs yourdir
yourdir/afaf, vs yourdir
[ vs hisdir
yourdir/afaf, vs hisdir
mydir/afa vs hisdir
] vs hisdir
[ vs hisdir
hisdir/rest, vs hisdir
mydir yourdir hisdir
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ls
ansible		jenkinsparse	jenkinsparse.py	myjson		mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ cd ..
hongqizhang@hongqis-MacBook-Pro:~$ cd cloudtestbed/
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ ls
README.md	bash		cpp		golan		my.py		shef		webappdb
ansiable	bootstrap	dockcomp	java		puppet		terraform
ansible		cmake		dockfile	makeloop	python		terratest
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ ll
total 16
drwxr-xr-x  22 hongqizhang  staff   748 Sep 28 02:26 .
drwxr-xr-x+ 42 hongqizhang  staff  1428 Oct 16 21:30 ..
drwxr-xr-x  13 hongqizhang  staff   442 Aug 30 23:25 .git
-rw-r--r--   1 hongqizhang  staff   103 Aug 30 23:23 README.md
drwxr-xr-x   2 hongqizhang  staff    68 Aug 30 23:24 ansiable
drwxr-xr-x  12 hongqizhang  staff   408 Aug 30 23:24 ansible
drwxr-xr-x   4 hongqizhang  staff   136 Sep 24 02:27 bash
drwxr-xr-x   4 hongqizhang  staff   136 Aug 30 23:24 bootstrap
drwxr-xr-x  12 hongqizhang  staff   408 Aug 30 23:24 cmake
drwxr-xr-x   5 hongqizhang  staff   170 Aug 30 23:24 cpp
drwxr-xr-x   2 hongqizhang  staff    68 Aug 30 23:24 dockcomp
drwxr-xr-x   2 hongqizhang  staff    68 Aug 30 23:24 dockfile
drwxr-xr-x   6 hongqizhang  staff   204 Aug 30 23:24 golan
drwxr-xr-x  12 hongqizhang  staff   408 Aug 30 23:24 java
drwxr-xr-x  11 hongqizhang  staff   374 Aug 30 23:24 makeloop
-rw-r--r--   1 hongqizhang  staff   362 Aug 30 23:24 my.py
drwxr-xr-x   2 hongqizhang  staff    68 Aug 30 23:24 puppet
drwxr-xr-x  12 hongqizhang  staff   408 Sep 24 19:01 python
drwxr-xr-x   2 hongqizhang  staff    68 Aug 30 23:24 shef
drwxr-xr-x  10 hongqizhang  staff   340 Sep 28 02:26 terraform
drwxr-xr-x   8 hongqizhang  staff   272 Aug 30 23:24 terratest
drwxr-xr-x  18 hongqizhang  staff   612 Aug 30 23:24 webappdb
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ cd ..
hongqizhang@hongqis-MacBook-Pro:~$ cd testbed/
hongqizhang@hongqis-MacBook-Pro:~/testbed$ ll
total 16
drwxr-xr-x  21 hongqizhang  staff   714 Sep 25 02:15 .
drwxr-xr-x+ 42 hongqizhang  staff  1428 Oct 16 21:30 ..
drwxr-xr-x   2 hongqizhang  staff    68 Jun 17 15:15 ansiable
drwxr-xr-x  12 hongqizhang  staff   408 Aug 15 03:21 ansible
drwxr-xr-x   4 hongqizhang  staff   136 Jul 25 21:21 bash
drwxr-xr-x   4 hongqizhang  staff   136 Aug 18 03:12 bootstrap
drwxr-xr-x  12 hongqizhang  staff   408 Jul 25 22:34 cmake
drwxr-xr-x   5 hongqizhang  staff   170 Jul 25 21:48 cpp
drwxr-xr-x   2 hongqizhang  staff    68 Jun 17 15:15 dockcomp
drwxr-xr-x   2 hongqizhang  staff    68 Jun 17 15:15 dockfile
drwxr-xr-x   6 hongqizhang  staff   204 Jul 25 21:31 golan
drwxr-xr-x  12 hongqizhang  staff   408 Jul 25 21:44 java
drwxr-xr-x  11 hongqizhang  staff   374 Aug  1 16:15 makeloop
-rw-r--r--   1 hongqizhang  staff   362 Jul 16 20:54 my.py
drwxr-xr-x   2 hongqizhang  staff    68 Jun 17 15:16 puppet
drwxr-xr-x  12 hongqizhang  staff   408 Aug  2 20:02 python
drwxr-xr-x   2 hongqizhang  staff    68 Jun 17 15:16 shef
drwxr-xr-x  54 hongqizhang  staff  1836 Sep 28 03:47 terraform
-rw-r--r--   1 hongqizhang  staff   317 Sep 25 02:15 terraform.tfstate
drwxr-xr-x   8 hongqizhang  staff   272 Jul 28 13:53 terratest
drwxr-xr-x  18 hongqizhang  staff   612 Aug 13 20:54 webappdb
hongqizhang@hongqis-MacBook-Pro:~/testbed$ cd ..
hongqizhang@hongqis-MacBook-Pro:~$ cd cloudtestbed/
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ ls
README.md	bash		cpp		golan		my.py		shef		webappdb
ansiable	bootstrap	dockcomp	java		puppet		terraform
ansible		cmake		dockfile	makeloop	python		terratest
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ vim python/
.hello.py.swp  foo.txt        makefile       test.py        unittest.pyc   
.test.swp      hello.py       test           unittest.py    world.py       
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ vim python/hello.py 
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ vim python/world.py 
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ cd python/
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ vim hello.py 
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ ./hello.py
-bash: ./hello.py: Permission denied
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ chmod a+x hello.py 
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ ./hello.py 
Name :  Zara , Salary:  2000
Name :  Manni , Salary:  5000
Total Employee 2
Hello, Python! 2 3
Value of expression is 100
if var: expect
Current fruit : banana
Current fruit : apple
ticks from 1970: time.struct_time(tm_year=2017, tm_mon=10, tm_mday=16, tm_hour=21, tm_min=50, tm_sec=31, tm_wday=0, tm_yday=289, tm_isdst=1)
Enter your input: afaf
Received input is :  afaf
Name of the file:  foo.txt
Read String is :  Python is 
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ ll
total 104
drwxr-xr-x  12 hongqizhang  staff    408 Oct 16 21:50 .
drwxr-xr-x  22 hongqizhang  staff    748 Oct 16 21:49 ..
-rw-r--r--   1 hongqizhang  staff  12288 Aug 30 23:24 .hello.py.swp
-rw-r--r--   1 hongqizhang  staff  12288 Aug 30 23:24 .test.swp
-rw-r--r--   1 hongqizhang  staff     45 Oct 16 21:50 foo.txt
-rwxr-xr-x   1 hongqizhang  staff   1542 Oct 16 21:49 hello.py
-rw-r--r--   1 hongqizhang  staff     53 Aug 30 23:24 makefile
-rw-r--r--   1 hongqizhang  staff      0 Aug 30 23:24 test
-rw-r--r--   1 hongqizhang  staff    385 Aug 30 23:24 test.py
-rw-r--r--   1 hongqizhang  staff    540 Aug 30 23:24 unittest.py
-rw-r--r--   1 hongqizhang  staff   1213 Aug 30 23:24 unittest.pyc
-rw-r--r--   1 hongqizhang  staff    556 Sep 24 19:01 world.py
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ chmod +x *
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ ./world.py 
./world.py: line 1: import: command not found
./world.py: line 2: import: command not found
./world.py: line 5: syntax error near unexpected token `('
./world.py: line 5: `def print_time( threadName, delay):'
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ ./test.py 
hello world
I am not
 I am two
else zero
yi
fyi
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ touch HowtoBuild
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ vim HowtoBuild 
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ vim HowtoBuild 
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ df
Filesystem    512-blocks      Used Available Capacity iused      ifree %iused  Mounted on
/dev/disk1     234586112 121641584 112432528    52%  968221 4293999058    0%   /
devfs                371       371         0   100%     645          0  100%   /dev
map -hosts             0         0         0   100%       0          0  100%   /net
map auto_home          0         0         0   100%       0          0  100%   /home
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   ../bash/hello.sh
	modified:   foo.txt
	modified:   hello.py
	modified:   makefile
	modified:   test
	modified:   test.py
	modified:   unittest.py
	modified:   unittest.pyc
	modified:   world.py
	modified:   ../terraform/aws.tf
	modified:   ../terraform/terraform.tfstate
	modified:   ../terraform/terraform.tfstate.backup
	deleted:    ../terraform/terraform/aws.sample.tf
	deleted:    ../terraform/terraform/aws/aws.tf
	deleted:    ../terraform/terraform/aws/iam/main.tf
	deleted:    ../terraform/terraform/aws/instance/main.tf
	deleted:    ../terraform/terraform/aws/route53/dns/main.tf
	deleted:    ../terraform/terraform/aws/security_groups/main.tf
	deleted:    ../terraform/terraform/aws/ssh/main.tf
	deleted:    ../terraform/terraform/aws/vpc/main.tf
	deleted:    ../terraform/terraform/clc.sample.tf
	deleted:    ../terraform/terraform/clc/node/main.tf
	deleted:    ../terraform/terraform/cloudflare/dns-instance/main.tf
	deleted:    ../terraform/terraform/cloudflare/dns-roundrobin/main.tf
	deleted:    ../terraform/terraform/cloudflare/main.tf
	deleted:    ../terraform/terraform/digitalocean.sample.tf
	deleted:    ../terraform/terraform/digitalocean/instance/main.tf
	deleted:    ../terraform/terraform/digitalocean/keypair/main.tf
	deleted:    ../terraform/terraform/dnsimple/dns/main.tf
	deleted:    ../terraform/terraform/gce.sample.tf
	deleted:    ../terraform/terraform/gce/dns/main.tf
	deleted:    ../terraform/terraform/gce/gce-init.sh
	deleted:    ../terraform/terraform/gce/gce.tf
	deleted:    ../terraform/terraform/gce/instance/main.tf
	deleted:    ../terraform/terraform/gce/lb/main.tf
	deleted:    ../terraform/terraform/gce/network/main.tf
	deleted:    ../terraform/terraform/openstack-modules.sample.tf
	deleted:    ../terraform/terraform/openstack/floating-ip/main.tf
	deleted:    ../terraform/terraform/openstack/instance/main.tf
	deleted:    ../terraform/terraform/openstack/keypair/main.tf
	deleted:    ../terraform/terraform/openstack/keypair_v2/main.tf
	deleted:    ../terraform/terraform/openstack/network/main.tf
	deleted:    ../terraform/terraform/softlayer.sample.tf
	deleted:    ../terraform/terraform/softlayer/hosts/main.tf
	deleted:    ../terraform/terraform/softlayer/keypair/main.tf
	deleted:    ../terraform/terraform/triton.sample.tf
	deleted:    ../terraform/terraform/triton/instance/main.tf
	deleted:    ../terraform/terraform/triton/keypair/main.tf
	deleted:    ../terraform/terraform/triton/network/main.tf
	deleted:    ../terraform/terraform/vsphere.sample.tf
	deleted:    ../terraform/terraform/vsphere/main.tf

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	HowtoBuild
	../terraform/.aws.tf.swp
	../terraform/myterraform/
	../terraform/terraform.py

no changes added to commit (use "git add" and/or "git commit -a")
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git add HowtoBuild 
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git commit -a -m ""

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'hongqizhang@hongqis-MBP.(none)')
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git config --global user.email "zhanghongqi@hotmail.com"
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git commit -a -m ""
Aborting commit due to empty commit message.
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git log
commit 6e75a4f7428b1cbd720725b3e41f52101a92597d
Author: hongqi zhang <hongqizhang@hongqis-MacBook-Pro.local>
Date:   Wed Aug 30 20:25:27 2017 -0700

    init

commit b0b599e4ff6ef094fa6d36d94ab42140ec333c8e
Author: hqzhang <zhanghongqi@hotmail.com>
Date:   Sun Aug 13 18:16:25 2017 -0700

    Update README.md

commit 3dfc176233e98b3faaa805477244b6e0ebf195a8
Author: hongqi zhang <hongqizhang@hongqis-MacBook-Pro.local>
Date:   Sun Aug 13 17:50:11 2017 -0700

    add README.md
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   HowtoBuild

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   ../bash/hello.sh
	modified:   foo.txt
	modified:   hello.py
	modified:   makefile
	modified:   test
	modified:   test.py
	modified:   unittest.py
	modified:   unittest.pyc
	modified:   world.py
	modified:   ../terraform/aws.tf
	modified:   ../terraform/terraform.tfstate
	modified:   ../terraform/terraform.tfstate.backup
	deleted:    ../terraform/terraform/aws.sample.tf
	deleted:    ../terraform/terraform/aws/aws.tf
	deleted:    ../terraform/terraform/aws/iam/main.tf
	deleted:    ../terraform/terraform/aws/instance/main.tf
	deleted:    ../terraform/terraform/aws/route53/dns/main.tf
	deleted:    ../terraform/terraform/aws/security_groups/main.tf
	deleted:    ../terraform/terraform/aws/ssh/main.tf
	deleted:    ../terraform/terraform/aws/vpc/main.tf
	deleted:    ../terraform/terraform/clc.sample.tf
	deleted:    ../terraform/terraform/clc/node/main.tf
	deleted:    ../terraform/terraform/cloudflare/dns-instance/main.tf
	deleted:    ../terraform/terraform/cloudflare/dns-roundrobin/main.tf
	deleted:    ../terraform/terraform/cloudflare/main.tf
	deleted:    ../terraform/terraform/digitalocean.sample.tf
	deleted:    ../terraform/terraform/digitalocean/instance/main.tf
	deleted:    ../terraform/terraform/digitalocean/keypair/main.tf
	deleted:    ../terraform/terraform/dnsimple/dns/main.tf
	deleted:    ../terraform/terraform/gce.sample.tf
	deleted:    ../terraform/terraform/gce/dns/main.tf
	deleted:    ../terraform/terraform/gce/gce-init.sh
	deleted:    ../terraform/terraform/gce/gce.tf
	deleted:    ../terraform/terraform/gce/instance/main.tf
	deleted:    ../terraform/terraform/gce/lb/main.tf
	deleted:    ../terraform/terraform/gce/network/main.tf
	deleted:    ../terraform/terraform/openstack-modules.sample.tf
	deleted:    ../terraform/terraform/openstack/floating-ip/main.tf
	deleted:    ../terraform/terraform/openstack/instance/main.tf
	deleted:    ../terraform/terraform/openstack/keypair/main.tf
	deleted:    ../terraform/terraform/openstack/keypair_v2/main.tf
	deleted:    ../terraform/terraform/openstack/network/main.tf
	deleted:    ../terraform/terraform/softlayer.sample.tf
	deleted:    ../terraform/terraform/softlayer/hosts/main.tf
	deleted:    ../terraform/terraform/softlayer/keypair/main.tf
	deleted:    ../terraform/terraform/triton.sample.tf
	deleted:    ../terraform/terraform/triton/instance/main.tf
	deleted:    ../terraform/terraform/triton/keypair/main.tf
	deleted:    ../terraform/terraform/triton/network/main.tf
	deleted:    ../terraform/terraform/vsphere.sample.tf
	deleted:    ../terraform/terraform/vsphere/main.tf

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	../terraform/.aws.tf.swp
	../terraform/myterraform/
	../terraform/terraform.py

hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git commit -a 
[master e441df8] ok
 52 files changed, 824 insertions(+), 3235 deletions(-)
 create mode 100644 python/HowtoBuild
 mode change 100644 => 100755 python/foo.txt
 mode change 100644 => 100755 python/hello.py
 mode change 100644 => 100755 python/makefile
 mode change 100644 => 100755 python/test
 mode change 100644 => 100755 python/test.py
 mode change 100644 => 100755 python/unittest.py
 mode change 100644 => 100755 python/unittest.pyc
 mode change 100644 => 100755 python/world.py
 delete mode 100644 terraform/terraform/aws.sample.tf
 delete mode 100644 terraform/terraform/aws/aws.tf
 delete mode 100644 terraform/terraform/aws/iam/main.tf
 delete mode 100644 terraform/terraform/aws/instance/main.tf
 delete mode 100644 terraform/terraform/aws/route53/dns/main.tf
 delete mode 100644 terraform/terraform/aws/security_groups/main.tf
 delete mode 100644 terraform/terraform/aws/ssh/main.tf
 delete mode 100644 terraform/terraform/aws/vpc/main.tf
 delete mode 100644 terraform/terraform/clc.sample.tf
 delete mode 100644 terraform/terraform/clc/node/main.tf
 delete mode 100644 terraform/terraform/cloudflare/dns-instance/main.tf
 delete mode 100644 terraform/terraform/cloudflare/dns-roundrobin/main.tf
 delete mode 100644 terraform/terraform/cloudflare/main.tf
 delete mode 100644 terraform/terraform/digitalocean.sample.tf
 delete mode 100644 terraform/terraform/digitalocean/instance/main.tf
 delete mode 100644 terraform/terraform/digitalocean/keypair/main.tf
 delete mode 100644 terraform/terraform/dnsimple/dns/main.tf
 delete mode 100644 terraform/terraform/gce.sample.tf
 delete mode 100644 terraform/terraform/gce/dns/main.tf
 delete mode 100755 terraform/terraform/gce/gce-init.sh
 delete mode 100644 terraform/terraform/gce/gce.tf
 delete mode 100644 terraform/terraform/gce/instance/main.tf
 delete mode 100644 terraform/terraform/gce/lb/main.tf
 delete mode 100644 terraform/terraform/gce/network/main.tf
 delete mode 100644 terraform/terraform/openstack-modules.sample.tf
 delete mode 100644 terraform/terraform/openstack/floating-ip/main.tf
 delete mode 100644 terraform/terraform/openstack/instance/main.tf
 delete mode 100644 terraform/terraform/openstack/keypair/main.tf
 delete mode 100644 terraform/terraform/openstack/keypair_v2/main.tf
 delete mode 100644 terraform/terraform/openstack/network/main.tf
 delete mode 100644 terraform/terraform/softlayer.sample.tf
 delete mode 100644 terraform/terraform/softlayer/hosts/main.tf
 delete mode 100644 terraform/terraform/softlayer/keypair/main.tf
 delete mode 100644 terraform/terraform/triton.sample.tf
 delete mode 100644 terraform/terraform/triton/instance/main.tf
 delete mode 100644 terraform/terraform/triton/keypair/main.tf
 delete mode 100644 terraform/terraform/triton/network/main.tf
 delete mode 100644 terraform/terraform/vsphere.sample.tf
 delete mode 100644 terraform/terraform/vsphere/main.tf
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git status
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	../terraform/.aws.tf.swp
	../terraform/myterraform/
	../terraform/terraform.py

nothing added to commit but untracked files present (use "git add" to track)
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git push
To https://github.com/hqzhang/cloudtestbed.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'https://github.com/hqzhang/cloudtestbed.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git pull
remote: Counting objects: 1360, done.
remote: Total 1360 (delta 3), reused 3 (delta 3), pack-reused 1357
Receiving objects: 100% (1360/1360), 18.15 MiB | 6.58 MiB/s, done.
Resolving deltas: 100% (562/562), completed with 2 local objects.
From https://github.com/hqzhang/cloudtestbed
   6e75a4f..a126d8e  master     -> origin/master
Merge made by the 'recursive' strategy.
 CppCourses/Cppdemo/l2/part1/s1/stocks.cc                                                       |   78 +
 CppCourses/Cppdemo/l2/part1/s2/a.out                                                           |  Bin 0 -> 11224 bytes
 CppCourses/Cppdemo/l2/part1/s2/stock1.cc                                                       |   64 +
 CppCourses/Cppdemo/l2/part1/s2/stock1.h                                                        |   24 +
 CppCourses/Cppdemo/l2/part1/s2/usestok1.cc                                                     |   28 +
 CppCourses/Cppdemo/l2/part1/s3/a.out                                                           |  Bin 0 -> 12056 bytes
 CppCourses/Cppdemo/l2/part1/s3/stock2.cc                                                       |   64 +
 CppCourses/Cppdemo/l2/part1/s3/stock2.h                                                        |   25 +
 CppCourses/Cppdemo/l2/part1/s3/usestok2.cc                                                     |   33 +
 CppCourses/Cppdemo/l2/part1/s4/stack.cc                                                        |   39 +
 CppCourses/Cppdemo/l2/part1/s4/stack.h                                                         |   22 +
 CppCourses/Cppdemo/l2/part1/s4/stacker.cc                                                      |   47 +
 CppCourses/Cppdemo/l2/part1/s5/use_vect.cc                                                     |   39 +
 CppCourses/Cppdemo/l2/part1/s5/vector1.cc                                                      |   92 +
 CppCourses/Cppdemo/l2/part1/s5/vector1.h                                                       |   33 +
 CppCourses/Cppdemo/l2/part1/s6/randwalk.cc                                                     |   46 +
 CppCourses/Cppdemo/l2/part1/s6/vector2.cc                                                      |  158 ++
 CppCourses/Cppdemo/l2/part1/s6/vector2.h                                                       |   37 +
 CppCourses/Cppdemo/l2/part2/n1/bankacct.cc                                                     |   46 +
 CppCourses/Cppdemo/l2/part2/n1/bankacct.h                                                      |   20 +
 CppCourses/Cppdemo/l2/part2/n1/usebank.cc                                                      |   21 +
 CppCourses/Cppdemo/l2/part2/n2/bankacct.cc                                                     |   46 +
 CppCourses/Cppdemo/l2/part2/n2/bankacct.h                                                      |   20 +
 CppCourses/Cppdemo/l2/part2/n2/overdrft.cc                                                     |   62 +
 CppCourses/Cppdemo/l2/part2/n2/overdrft.h                                                      |   25 +
 CppCourses/Cppdemo/l2/part2/n2/useover.cc                                                      |   30 +
 CppCourses/Cppdemo/l2/part2/n3/bankacct.cc                                                     |   46 +
 CppCourses/Cppdemo/l2/part2/n3/bankacct.h                                                      |   20 +
 CppCourses/Cppdemo/l2/part2/n3/overdrft.cc                                                     |   62 +
 CppCourses/Cppdemo/l2/part2/n3/overdrft.h                                                      |   25 +
 CppCourses/Cppdemo/l2/part2/n3/usevirt.cc                                                      |   49 +
 CppCourses/Cppdemo/l2/part2/n4/bankacct.cc                                                     |   46 +
 CppCourses/Cppdemo/l2/part2/n4/bankacct.h                                                      |   20 +
 CppCourses/Cppdemo/l2/part2/n4/overdrft.cc                                                     |   61 +
 CppCourses/Cppdemo/l2/part2/n4/overdrft.h                                                      |   25 +
 CppCourses/Cppdemo/l2/part2/n4/usevirt.cc                                                      |   49 +
 CppCourses/Cppdemo/l2/part2/n5/bankdyn.h                                                       |   22 +
 CppCourses/Cppdemo/l2/part2/n5/bankdyn2.cc                                                     |   71 +
 CppCourses/Cppdemo/l2/part2/n5/overdyn2.cc                                                     |   96 ++
 CppCourses/Cppdemo/l2/part2/n5/overdyn2.h                                                      |   29 +
 CppCourses/Cppdemo/l2/part2/n5/usedyn2.cc                                                      |   23 +
 CppCourses/Cppdemo/l2/part2/s1/stone.cc                                                        |   39 +
 CppCourses/Cppdemo/l2/part2/s1/stonewt.cc                                                      |   42 +
 CppCourses/Cppdemo/l2/part2/s1/stonewt.h                                                       |   21 +
 CppCourses/Cppdemo/l2/part2/s2/stone1.cc                                                       |   17 +
 CppCourses/Cppdemo/l2/part2/s2/stonewt1.cc                                                     |   51 +
 CppCourses/Cppdemo/l2/part2/s2/stonewt1.h                                                      |   23 +
 CppCourses/Cppdemo/l2/part2/s3/strng1.cc                                                       |   44 +
 CppCourses/Cppdemo/l2/part2/s3/strng1.h                                                        |   20 +
 CppCourses/Cppdemo/l2/part2/s3/vegnews.cc                                                      |   51 +
 CppCourses/Cppdemo/l2/part2/s4/problem1.cc                                                     |   20 +
 CppCourses/Cppdemo/l2/part2/s4/strng1.cc                                                       |   46 +
 CppCourses/Cppdemo/l2/part2/s4/strng1.h                                                        |   21 +
 CppCourses/Cppdemo/l2/part2/s5/problem2.cc                                                     |   16 +
 CppCourses/Cppdemo/l2/part2/s5/strng1.cc                                                       |   46 +
 CppCourses/Cppdemo/l2/part2/s5/strng1.h                                                        |   21 +
 CppCourses/Cppdemo/l2/part2/s6/problem3.cc                                                     |   16 +
 CppCourses/Cppdemo/l2/part2/s6/strng1.cc                                                       |   46 +
 CppCourses/Cppdemo/l2/part2/s6/strng1.h                                                        |   21 +
 CppCourses/Cppdemo/l2/part2/s7/sayings1.cc                                                     |   49 +
 CppCourses/Cppdemo/l2/part2/s7/strng2.cc                                                       |  102 ++
 CppCourses/Cppdemo/l2/part2/s7/strng2.h                                                        |   28 +
 CppCourses/Cppdemo/l2/part2/s8/saying2.cc                                                      |   59 +
 CppCourses/Cppdemo/l2/part2/s8/strng2.cc                                                       |  102 ++
 CppCourses/Cppdemo/l2/part2/s8/strng2.h                                                        |   28 +
 CppCourses/Cppdemo/l2/part2/s9/bank.cc                                                         |   95 ++
 CppCourses/Cppdemo/l2/part2/s9/queue.cc                                                        |   84 +
 CppCourses/Cppdemo/l2/part2/s9/queue.h                                                         |   43 +
 CppCourses/Cppdemo/s1/Debug/array.exe                                                          |  Bin 0 -> 507970 bytes
 CppCourses/Cppdemo/s1/Debug/array.ilk                                                          |  Bin 0 -> 763156 bytes
 CppCourses/Cppdemo/s1/Debug/array.obj                                                          |  Bin 0 -> 142548 bytes
 CppCourses/Cppdemo/s1/Debug/array.pch                                                          |  Bin 0 -> 2002596 bytes
 CppCourses/Cppdemo/s1/Debug/array.pdb                                                          |  Bin 0 -> 1065984 bytes
 CppCourses/Cppdemo/s1/Debug/literal.exe                                                        |  Bin 0 -> 512068 bytes
 CppCourses/Cppdemo/s1/Debug/literal.ilk                                                        |  Bin 0 -> 764152 bytes
 CppCourses/Cppdemo/s1/Debug/literal.obj                                                        |  Bin 0 -> 146871 bytes
 CppCourses/Cppdemo/s1/Debug/literal.pch                                                        |  Bin 0 -> 2002596 bytes
 CppCourses/Cppdemo/s1/Debug/literal.pdb                                                        |  Bin 0 -> 1065984 bytes
 CppCourses/Cppdemo/s1/Debug/return_ref.exe                                                     |  Bin 0 -> 507975 bytes
 CppCourses/Cppdemo/s1/Debug/return_ref.ilk                                                     |  Bin 0 -> 763000 bytes
 CppCourses/Cppdemo/s1/Debug/return_ref.obj                                                     |  Bin 0 -> 142753 bytes
 CppCourses/Cppdemo/s1/Debug/return_ref.pch                                                     |  Bin 0 -> 2002596 bytes
 CppCourses/Cppdemo/s1/Debug/return_ref.pdb                                                     |  Bin 0 -> 1065984 bytes
 CppCourses/Cppdemo/s1/Debug/sign.exe                                                           |  Bin 0 -> 512065 bytes
 CppCourses/Cppdemo/s1/Debug/sign.ilk                                                           |  Bin 0 -> 764656 bytes
 CppCourses/Cppdemo/s1/Debug/sign.obj                                                           |  Bin 0 -> 151010 bytes
 CppCourses/Cppdemo/s1/Debug/sign.pch                                                           |  Bin 0 -> 2002596 bytes
 CppCourses/Cppdemo/s1/Debug/sign.pdb                                                           |  Bin 0 -> 1065984 bytes
 CppCourses/Cppdemo/s1/Debug/vc60.idb                                                           |  Bin 0 -> 74752 bytes
 CppCourses/Cppdemo/s1/Debug/vc60.pdb                                                           |  Bin 0 -> 110592 bytes
 CppCourses/Cppdemo/s1/array.cpp                                                                |   13 +
 CppCourses/Cppdemo/s1/array.dsp                                                                |   88 +
 CppCourses/Cppdemo/s1/array.dsw                                                                |   29 +
 CppCourses/Cppdemo/s1/array.ncb                                                                |  Bin 0 -> 33792 bytes
 CppCourses/Cppdemo/s1/array.opt                                                                |  Bin 0 -> 48640 bytes
 CppCourses/Cppdemo/s1/array.plg                                                                |   32 +
 CppCourses/Cppdemo/s1/defaultparm.cpp                                                          |   40 +
 CppCourses/Cppdemo/s1/literal.cpp                                                              |   11 +
 CppCourses/Cppdemo/s1/literal.dsp                                                              |   88 +
 CppCourses/Cppdemo/s1/literal.dsw                                                              |   29 +
 CppCourses/Cppdemo/s1/literal.ncb                                                              |  Bin 0 -> 33792 bytes
 CppCourses/Cppdemo/s1/literal.opt                                                              |  Bin 0 -> 48640 bytes
 CppCourses/Cppdemo/s1/literal.plg                                                              |   32 +
 CppCourses/Cppdemo/s1/overload.cpp                                                             |   35 +
 CppCourses/Cppdemo/s1/return_ref.cpp                                                           |   27 +
 CppCourses/Cppdemo/s1/return_ref.dsp                                                           |   88 +
 CppCourses/Cppdemo/s1/return_ref.dsw                                                           |   29 +
 CppCourses/Cppdemo/s1/return_ref.ncb                                                           |  Bin 0 -> 41984 bytes
 CppCourses/Cppdemo/s1/return_ref.opt                                                           |  Bin 0 -> 48640 bytes
 CppCourses/Cppdemo/s1/return_ref.plg                                                           |   32 +
 CppCourses/Cppdemo/s1/sign.cpp                                                                 |   17 +
 CppCourses/Cppdemo/s1/sign.dsp                                                                 |   88 +
 CppCourses/Cppdemo/s1/sign.dsw                                                                 |   29 +
 CppCourses/Cppdemo/s1/sign.ncb                                                                 |  Bin 0 -> 33792 bytes
 CppCourses/Cppdemo/s1/sign.opt                                                                 |  Bin 0 -> 48640 bytes
 CppCourses/Cppdemo/s1/sign.plg                                                                 |   32 +
 CppCourses/Cppdemo/s1/string.cpp                                                               |   19 +
 CppCourses/Cppdemo/s1/string1.cpp                                                              |   19 +
 CppCourses/Cppdemo/s1/swap_ptr.cpp                                                             |   33 +
 CppCourses/Cppdemo/s1/swap_ref.cpp                                                             |   35 +
 CppCourses/Cppdemo/s1/union.cpp                                                                |   51 +
 CppCourses/Cppdemo/s3/nest/nested.cc                                                           |   30 +
 CppCourses/Cppdemo/s3/nest/queuetp.h                                                           |   93 +
 CppCourses/Cppdemo/s3/nest/strng2.cc                                                           |  102 ++
 CppCourses/Cppdemo/s3/nest/strng2.h                                                            |   28 +
 CppCourses/Cppdemo/s3/pair/pairs.cc                                                            |   56 +
 CppCourses/Cppdemo/s3/temp_array/arraytp.h                                                     |   52 +
 CppCourses/Cppdemo/s3/temp_array/twod.cc                                                       |   40 +
 CppCourses/Cppdemo/s3/temp_cls/makefile                                                        |   36 +
 CppCourses/Cppdemo/s3/temp_cls/stacktem.cc                                                     |   49 +
 CppCourses/Cppdemo/s3/temp_cls/stacktp.h                                                       |   59 +
 CppCourses/Cppdemo/s3/temp_cls/strng2.cc                                                       |  102 ++
 CppCourses/Cppdemo/s3/temp_cls/strng2.h                                                        |   28 +
 CppCourses/Cppdemo/s3/temp_friend/frnd2tmp.cpp                                                 |   54 +
 CppCourses/Cppdemo/s3/temp_friend/manyfrnd.cpp                                                 |   31 +
 CppCourses/Cppdemo/s3/temp_friend/tmp2tmp.cpp                                                  |   54 +
 CppCourses/Cppdemo/s3/temp_member/stacktp.h                                                    |   59 +
 CppCourses/Cppdemo/s3/temp_member/tempparm.cpp                                                 |   39 +
 CppCourses/Cppdemo/s3/temp_member/tmpmemb.cpp                                                  |   36 +
 CppCourses/Cppdemo/s3/temp_member/tmpmemb1.cpp                                                 |   50 +
 CppCourses/Cppdemo/s4/s4/auto_ptr/auto.cpp                                                     |   29 +
 CppCourses/Cppdemo/s4/s4/except1/error1.cc                                                     |   32 +
 CppCourses/Cppdemo/s4/s4/except1/error2.cc                                                     |   40 +
 CppCourses/Cppdemo/s4/s4/except1/error3.cc                                                     |   36 +
 CppCourses/Cppdemo/s4/s4/except1/error4.cc                                                     |   45 +
 CppCourses/Cppdemo/s4/s4/except1/error5.cc                                                     |   37 +
 CppCourses/Cppdemo/s4/s4/except1/exc_cls/arraydbe.cc                                           |  112 ++
 CppCourses/Cppdemo/s4/s4/except1/exc_cls/arraydbe.h                                            |   39 +
 CppCourses/Cppdemo/s4/s4/except1/exc_cls/exceptar.cc                                           |   37 +
 CppCourses/Cppdemo/s4/s4/except2/excpt_inh/arraydbe.cc                                         |  112 ++
 CppCourses/Cppdemo/s4/s4/except2/excpt_inh/arraydbe.h                                          |   39 +
 CppCourses/Cppdemo/s4/s4/except2/excpt_inh/excptinh.cc                                         |   53 +
 CppCourses/Cppdemo/s4/s4/except2/excpt_inh/limarre.cc                                          |   28 +
 CppCourses/Cppdemo/s4/s4/except2/excpt_inh/limarre.h                                           |   44 +
 CppCourses/Cppdemo/s4/s4/except2/new_exc/newexcp.cc                                            |   35 +
 CppCourses/Cppdemo/s4/s4/friend_class/tv.cc                                                    |   55 +
 CppCourses/Cppdemo/s4/s4/friend_class/tv.h                                                     |   49 +
 CppCourses/Cppdemo/s4/s4/friend_class/use_tv.cc                                                |   32 +
 CppCourses/Cppdemo/s4/s4/friend_member/tv.cc                                                   |   55 +
 CppCourses/Cppdemo/s4/s4/friend_member/tvfm.h                                                  |   68 +
 CppCourses/Cppdemo/s4/s4/friend_member/use_tv1.cc                                              |   32 +
 CppCourses/Cppdemo/s4/s4/nest/nested.cc                                                        |   30 +
 CppCourses/Cppdemo/s4/s4/nest/queuetp.h                                                        |   93 +
 CppCourses/Cppdemo/s4/s4/nest/strng2.cc                                                        |  102 ++
 CppCourses/Cppdemo/s4/s4/nest/strng2.h                                                         |   28 +
 CppCourses/Cppdemo/s4/s4/rtti/constcast.cc                                                     |   30 +
 CppCourses/Cppdemo/s4/s4/rtti/rtti1.cc                                                         |   67 +
 CppCourses/Cppdemo/s4/s4/rtti/rtti2.cc                                                         |   72 +
 CppCourses/Cppdemo/s5/iostream/fmt0_fill.cpp                                                   |   19 +
 CppCourses/Cppdemo/s5/iostream/fmt1_precise.cpp                                                |   18 +
 CppCourses/Cppdemo/s5/iostream/fmt2_width.cpp                                                  |   24 +
 CppCourses/Cppdemo/s5/iostream/fmt3_defaults.cpp                                               |   31 +
 CppCourses/Cppdemo/s5/iostream/fmt4_showpt.cpp                                                 |   19 +
 CppCourses/Cppdemo/s5/iostream/fmt5_setf2.cpp                                                  |   54 +
 CppCourses/Cppdemo/s5/iostream/fmt6_manip.cpp                                                  |   25 +
 CppCourses/Cppdemo/s5/iostream/fmt7_iomanip.cpp                                                |   30 +
 CppCourses/Cppdemo/s5/iostream/fs0_binary.cpp                                                  |   84 +
 CppCourses/Cppdemo/s5/iostream/fs1_random.cpp                                                  |  108 ++
 CppCourses/Cppdemo/s5/iostream/ios_checkit.cpp                                                 |   24 +
 CppCourses/Cppdemo/s5/iostream/is0_peeker.cpp                                                  |   48 +
 CppCourses/Cppdemo/s5/iostream/is0_truncate.cpp                                                |   25 +
 CppCourses/Cppdemo/s5/iostream/is1_getfun.cpp                                                  |   31 +
 CppCourses/Cppdemo/s5/iostream/os_write.cpp                                                    |   32 +
 CppCourses/Cppdemo/s5/iostream/ss0_strin.cpp                                                   |   15 +
 CppCourses/Cppdemo/s5/iostream/ss1_strout.cpp                                                  |   23 +
 CppCourses/Cppdemo/s5/overflow.cpp                                                             |   43 +
 CppCourses/Cppdemo/s6/proc/clrfl.c                                                             |   17 +
 CppCourses/Cppdemo/s6/proc/doatexit.c                                                          |   31 +
 CppCourses/Cppdemo/s6/proc/echoall.c                                                           |   17 +
 CppCourses/Cppdemo/s6/proc/echoarg.c                                                           |   11 +
 CppCourses/Cppdemo/s6/proc/error.c                                                             |   98 ++
 CppCourses/Cppdemo/s6/proc/exec1.c                                                             |   31 +
 CppCourses/Cppdemo/s6/proc/fifo1.c                                                             |   31 +
 CppCourses/Cppdemo/s6/proc/fork1.c                                                             |   27 +
 CppCourses/Cppdemo/s6/proc/fork2.c                                                             |   35 +
 CppCourses/Cppdemo/s6/proc/ourhdr.h                                                            |  108 ++
 CppCourses/Cppdemo/s6/proc/pipe1.c                                                             |   27 +
 CppCourses/Cppdemo/s6/proc/pipe2.c                                                             |   59 +
 CppCourses/Cppdemo/s6/proc/popen2.c                                                            |   30 +
 CppCourses/Cppdemo/s6/proc/prexit.c                                                            |   22 +
 CppCourses/Cppdemo/s6/proc/pruids.c                                                            |    8 +
 CppCourses/Cppdemo/s6/proc/shell1.c                                                            |   31 +
 CppCourses/Cppdemo/s6/proc/shell2.c                                                            |   43 +
 CppCourses/Cppdemo/s6/proc/system.c                                                            |   31 +
 CppCourses/Cppdemo/s6/proc/systest1.c                                                          |   23 +
 CppCourses/Cppdemo/s6/proc/systest2.c                                                          |   34 +
 CppCourses/Cppdemo/s6/proc/systest3.c                                                          |   16 +
 CppCourses/Cppdemo/s6/proc/tellwait1.c                                                         |   30 +
 CppCourses/Cppdemo/s6/proc/tellwait2.c                                                         |   34 +
 CppCourses/Cppdemo/s6/proc/vfork1.c                                                            |   26 +
 CppCourses/Cppdemo/s6/proc/vfork2.c                                                            |   32 +
 CppCourses/Cppdemo/s6/proc/wait1.c                                                             |   39 +
 CppCourses/Cppdemo/s6/proc/zombie.c                                                            |   20 +
 CppCourses/Cppdemo/s6/sess/daemoninit.c                                                        |   24 +
 CppCourses/Cppdemo/s6/sess/error.c                                                             |   98 ++
 CppCourses/Cppdemo/s6/sess/orphan.c                                                            |   48 +
 CppCourses/Cppdemo/s6/sess/ourhdr.h                                                            |  108 ++
 CppCourses/Cppdemo/s6/sess/tdaemon2.c                                                          |   20 +
 CppCourses/Cppdemo/s6/uipc/client1.c                                                           |   33 +
 CppCourses/Cppdemo/s6/uipc/client2.c                                                           |   46 +
 CppCourses/Cppdemo/s6/uipc/cliserv2.h                                                          |   15 +
 CppCourses/Cppdemo/s6/uipc/error.c                                                             |   98 ++
 CppCourses/Cppdemo/s6/uipc/incr1.c                                                             |   38 +
 CppCourses/Cppdemo/s6/uipc/incr2.c                                                             |   43 +
 CppCourses/Cppdemo/s6/uipc/incr2private.c                                                      |   43 +
 CppCourses/Cppdemo/s6/uipc/incr3.c                                                             |   45 +
 CppCourses/Cppdemo/s6/uipc/incr_dev_zero.c                                                     |   44 +
 CppCourses/Cppdemo/s6/uipc/incr_map_anon.c                                                     |   43 +
 CppCourses/Cppdemo/s6/uipc/semcreate.c                                                         |   30 +
 CppCourses/Cppdemo/s6/uipc/semgetvalue.c                                                       |   17 +
 CppCourses/Cppdemo/s6/uipc/sempost.c                                                           |   18 +
 CppCourses/Cppdemo/s6/uipc/semsysconf.c                                                        |    8 +
 CppCourses/Cppdemo/s6/uipc/semunlink.c                                                         |   12 +
 CppCourses/Cppdemo/s6/uipc/semwait.c                                                           |   18 +
 CppCourses/Cppdemo/s6/uipc/server1.c                                                           |   30 +
 CppCourses/Cppdemo/s6/uipc/server2.c                                                           |   54 +
 CppCourses/Cppdemo/s6/uipc/shmcreate.c                                                         |   28 +
 CppCourses/Cppdemo/s6/uipc/shmread.c                                                           |   26 +
 CppCourses/Cppdemo/s6/uipc/shmunlink.c                                                         |   12 +
 CppCourses/Cppdemo/s6/uipc/shmwrite.c                                                          |   25 +
 CppCourses/Cppdemo/s6/uipc/sleep_us.c                                                          |   35 +
 CppCourses/Cppdemo/s6/uipc/test1.c                                                             |   35 +
 CppCourses/Cppdemo/s6/uipc/test2.c                                                             |   23 +
 CppCourses/Cppdemo/s6/uipc/test3.c                                                             |   35 +
 CppCourses/Cppdemo/s6/uipc/unpipc.h                                                            |  414 +++++
 CppCourses/Cppdemo/s7/mt/alarm.c                                                               |   34 +
 CppCourses/Cppdemo/s7/mt/alarm_cond.c                                                          |  198 +++
 CppCourses/Cppdemo/s7/mt/alarm_fork.c                                                          |   56 +
 CppCourses/Cppdemo/s7/mt/alarm_mutex.c                                                         |  175 ++
 CppCourses/Cppdemo/s7/mt/alarm_thread.c                                                        |   59 +
 CppCourses/Cppdemo/s7/mt/backoff.c                                                             |  199 +++
 CppCourses/Cppdemo/s7/mt/cancel.c                                                              |   65 +
 CppCourses/Cppdemo/s7/mt/cancel_async.c                                                        |  130 ++
 CppCourses/Cppdemo/s7/mt/cancel_cleanup.c                                                      |  100 ++
 CppCourses/Cppdemo/s7/mt/cancel_disable.c                                                      |   68 +
 CppCourses/Cppdemo/s7/mt/cancel_subcontract.c                                                  |  115 ++
 CppCourses/Cppdemo/s7/mt/cond.c                                                                |   95 ++
 CppCourses/Cppdemo/s7/mt/cond_attr.c                                                           |   34 +
 CppCourses/Cppdemo/s7/mt/cond_dynamic.c                                                        |   40 +
 CppCourses/Cppdemo/s7/mt/cond_static.c                                                         |   27 +
 CppCourses/Cppdemo/s7/mt/errors.h                                                              |   49 +
 CppCourses/Cppdemo/s7/mt/hello.c                                                               |   28 +
 CppCourses/Cppdemo/s7/mt/inertia.c                                                             |   56 +
 CppCourses/Cppdemo/s7/mt/lifecycle.c                                                           |   36 +
 CppCourses/Cppdemo/s7/mt/makefile                                                              |    3 +
 CppCourses/Cppdemo/s7/mt/mutex_attr.c                                                          |   35 +
 CppCourses/Cppdemo/s7/mt/mutex_dynamic.c                                                       |   33 +
 CppCourses/Cppdemo/s7/mt/mutex_static.c                                                        |   23 +
 CppCourses/Cppdemo/s7/mt/once.c                                                                |   71 +
 CppCourses/Cppdemo/s7/mt/rwlock.c                                                              |  276 +++
 CppCourses/Cppdemo/s7/mt/rwlock.h                                                              |   49 +
 CppCourses/Cppdemo/s7/mt/rwlock_main.c                                                         |  166 ++
 CppCourses/Cppdemo/s7/mt/rwlock_try_main.c                                                     |  156 ++
 CppCourses/Cppdemo/s7/mt/sched_attr.c                                                          |  118 ++
 CppCourses/Cppdemo/s7/mt/sched_thread.c                                                        |   88 +
 CppCourses/Cppdemo/s7/mt/semaphore_signal.c                                                    |  116 ++
 CppCourses/Cppdemo/s7/mt/semaphore_wait.c                                                      |   83 +
 CppCourses/Cppdemo/s7/mt/thread.c                                                              |   31 +
 CppCourses/Cppdemo/s7/mt/thread_attr.c                                                         |   70 +
 CppCourses/Cppdemo/s7/mt/thread_error.c                                                        |   29 +
 CppCourses/Cppdemo/s7/mt/trylock.c                                                             |  120 ++
 CppCourses/Cppdemo/s7/mt/tsd_destructor.c                                                      |  118 ++
 CppCourses/Cppdemo/s7/mt/tsd_once.c                                                            |   81 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/Makefile                                                   |   25 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/exception.cpp                                              |   28 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/friends.cpp                                                |  105 ++
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/bthread.h                                          |    8 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/cancellation.h                                     |   78 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/exception.h                                        |   76 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/posixthread.h                                      |  170 ++
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/private.h                                          |   56 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/slog.h                                             |  192 +++
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/synchronization.h                                  |  402 +++++
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/systime.h                                          |   52 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/thread.h                                           |  689 ++++++++
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/threadkey.h                                        |  109 ++
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/mutex.cpp                                                  |  385 +++++
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/semaphore.cpp                                              |   46 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/slog.cpp                                                   |  249 +++
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/slogtest.cpp                                               |   41 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/systime.cpp                                                |   34 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/thread.cpp                                                 |  880 ++++++++++
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/thread1.cpp                                                |  150 ++
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/thread2.cpp                                                |   58 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/thread3.cpp                                                |   48 +
 CppCourses/Cppdemo/s7/thr_hw/thr_hw/threadkey.cpp                                              |   74 +
 CppCourses/Cppdemo/s7/thr_hw/thread_hw.pdf                                                     |  Bin 0 -> 72206 bytes
 CppCourses/Cppdemo/s8/Makefile                                                                 |   92 +
 CppCourses/Cppdemo/s8/checkopts.c                                                              |  135 ++
 CppCourses/Cppdemo/s8/daytimetcpcli.c                                                          |   34 +
 CppCourses/Cppdemo/s8/daytimetcpsrv.c                                                          |   32 +
 CppCourses/Cppdemo/s8/daytimetcpsrv1.c                                                         |   37 +
 CppCourses/Cppdemo/s8/lib/Makefile                                                             |   16 +
 CppCourses/Cppdemo/s8/lib/error.c                                                              |  109 ++
 CppCourses/Cppdemo/s8/lib/isfdtype.c                                                           |   19 +
 CppCourses/Cppdemo/s8/lib/readline.c                                                           |   61 +
 CppCourses/Cppdemo/s8/lib/readn.c                                                              |   37 +
 CppCourses/Cppdemo/s8/lib/signal.c                                                             |   12 +
 CppCourses/Cppdemo/s8/lib/sock_ntop.c                                                          |   68 +
 CppCourses/Cppdemo/s8/lib/sockfd_to_family.c                                                   |   29 +
 CppCourses/Cppdemo/s8/lib/str_cli.c                                                            |   17 +
 CppCourses/Cppdemo/s8/lib/str_echo.c                                                           |   15 +
 CppCourses/Cppdemo/s8/lib/unpthread.h                                                          |   31 +
 CppCourses/Cppdemo/s8/lib/wraplib.c                                                            |   31 +
 CppCourses/Cppdemo/s8/lib/wrappthread.c                                                        |  188 +++
 CppCourses/Cppdemo/s8/lib/wrapsock.c                                                           |  227 +++
 CppCourses/Cppdemo/s8/lib/wrapstdio.c                                                          |   52 +
 CppCourses/Cppdemo/s8/lib/wrapunix.c                                                           |  254 +++
 CppCourses/Cppdemo/s8/lib/writen.c                                                             |   33 +
 CppCourses/Cppdemo/s8/prdefaults.c                                                             |   59 +
 CppCourses/Cppdemo/s8/rcvbuf.c                                                                 |   36 +
 CppCourses/Cppdemo/s8/rcvbufset.c                                                              |   43 +
 CppCourses/Cppdemo/s8/sigchldwait.c                                                            |   12 +
 CppCourses/Cppdemo/s8/sigchldwaitpid.c                                                         |   12 +
 CppCourses/Cppdemo/s8/sockopt.c                                                                |   25 +
 CppCourses/Cppdemo/s8/strcliselect01.c                                                         |   29 +
 CppCourses/Cppdemo/s8/strcliselect02.c                                                         |   41 +
 CppCourses/Cppdemo/s8/tcpcli01.c                                                               |   24 +
 CppCourses/Cppdemo/s8/tcpcli04.c                                                               |   26 +
 CppCourses/Cppdemo/s8/tcpcli06.c                                                               |   25 +
 CppCourses/Cppdemo/s8/tcpcli07.c                                                               |   25 +
 CppCourses/Cppdemo/s8/tcpcli08.c                                                               |   27 +
 CppCourses/Cppdemo/s8/tcpserv01.c                                                              |   33 +
 CppCourses/Cppdemo/s8/tcpserv02.c                                                              |   36 +
 CppCourses/Cppdemo/s8/tcpserv03.c                                                              |   41 +
 CppCourses/Cppdemo/s8/tcpserv04.c                                                              |   41 +
 CppCourses/Cppdemo/s8/tcpservpoll01.c                                                          |   91 +
 CppCourses/Cppdemo/s8/tcpservselect01.c                                                        |   84 +
 CppCourses/Cppdemo/s8/unp.h                                                                    |  322 ++++
 CppCourses/Cppdemo/s9/copy.cc                                                                  |   29 +
 CppCourses/Cppdemo/s9/copyback.cc                                                              |   15 +
 CppCourses/Cppdemo/s9/diff.cpp                                                                 |   25 +
 CppCourses/Cppdemo/s9/findfirst.cc                                                             |   23 +
 CppCourses/Cppdemo/s9/foreach.cc                                                               |   40 +
 CppCourses/Cppdemo/s9/funadap.cc                                                               |   29 +
 CppCourses/Cppdemo/s9/heap.cc                                                                  |   28 +
 CppCourses/Cppdemo/s9/inserts.cc                                                               |   30 +
 CppCourses/Cppdemo/s9/list.cc                                                                  |   47 +
 CppCourses/Cppdemo/s9/makefile                                                                 |    8 +
 CppCourses/Cppdemo/s9/mismatch.cc                                                              |   16 +
 CppCourses/Cppdemo/s9/multmap.cc                                                               |   39 +
 CppCourses/Cppdemo/s9/mut.cc                                                                   |   23 +
 CppCourses/Cppdemo/s9/partialsum.cpp                                                           |   19 +
 CppCourses/Cppdemo/s9/plus.cpp                                                                 |   29 +
 CppCourses/Cppdemo/s9/set.cc                                                                   |   56 +
 CppCourses/Cppdemo/s9/setunion.cc                                                              |   31 +
 CppCourses/Cppdemo/s9/upper.cc                                                                 |   26 +
 CppCourses/Cppdemo/s9/usealgo.cc                                                               |   55 +
 CppCourses/Cppdemo/s9/vect2.cc                                                                 |   69 +
 CppCourses/Cppdemo/s9/vect3.cc                                                                 |   82 +
 CppCourses/Cppdemo/se11_http/http/.httpservice.cpp.swp                                         |  Bin 0 -> 16384 bytes
 CppCourses/Cppdemo/se11_http/http/exception.cpp                                                |   50 +
 CppCourses/Cppdemo/se11_http/http/friends.cpp                                                  |  105 ++
 CppCourses/Cppdemo/se11_http/http/httpservice.cpp                                              |  359 ++++
 CppCourses/Cppdemo/se11_http/http/in6addr.cpp                                                  |  382 +++++
 CppCourses/Cppdemo/se11_http/http/inaddr.cpp                                                   |  402 +++++
 CppCourses/Cppdemo/se11_http/http/include/address.h                                            |  832 +++++++++
 CppCourses/Cppdemo/se11_http/http/include/bthread.h                                            |    8 +
 CppCourses/Cppdemo/se11_http/http/include/cancellation.h                                       |   78 +
 CppCourses/Cppdemo/se11_http/http/include/common.h                                             |   92 +
 CppCourses/Cppdemo/se11_http/http/include/exception.h                                          |   78 +
 CppCourses/Cppdemo/se11_http/http/include/httpservice.h                                        |  217 +++
 CppCourses/Cppdemo/se11_http/http/include/nat.h                                                |   90 +
 CppCourses/Cppdemo/se11_http/http/include/poller.h                                             |   44 +
 CppCourses/Cppdemo/se11_http/http/include/posixthread.h                                        |  170 ++
 CppCourses/Cppdemo/se11_http/http/include/private.h                                            |   56 +
 CppCourses/Cppdemo/se11_http/http/include/response.h                                           |   30 +
 CppCourses/Cppdemo/se11_http/http/include/servicepool.h                                        |   20 +
 CppCourses/Cppdemo/se11_http/http/include/slog.h                                               |  192 +++
 CppCourses/Cppdemo/se11_http/http/include/socket.h                                             | 1879 +++++++++++++++++++++
 CppCourses/Cppdemo/se11_http/http/include/socketport.h                                         |  372 ++++
 CppCourses/Cppdemo/se11_http/http/include/strchar.h                                            |   68 +
 CppCourses/Cppdemo/se11_http/http/include/stringhash.h                                         |   18 +
 CppCourses/Cppdemo/se11_http/http/include/synchronization.h                                    |  412 +++++
 CppCourses/Cppdemo/se11_http/http/include/systime.h                                            |   52 +
 CppCourses/Cppdemo/se11_http/http/include/thread.h                                             |  690 ++++++++
 CppCourses/Cppdemo/se11_http/http/include/threadkey.h                                          |  109 ++
 CppCourses/Cppdemo/se11_http/http/include/timerport.h                                          |   83 +
 CppCourses/Cppdemo/se11_http/http/makefile                                                     |   41 +
 CppCourses/Cppdemo/se11_http/http/mutex.cpp                                                    |  385 +++++
 CppCourses/Cppdemo/se11_http/http/peer.cpp                                                     |  240 +++
 CppCourses/Cppdemo/se11_http/http/poller.cpp                                                   |   33 +
 CppCourses/Cppdemo/se11_http/http/request.cpp                                                  |  254 +++
 CppCourses/Cppdemo/se11_http/http/response.cpp                                                 |  426 +++++
 CppCourses/Cppdemo/se11_http/http/semaphore.cpp                                                |   46 +
 CppCourses/Cppdemo/se11_http/http/servicepool.cpp                                              |   50 +
 CppCourses/Cppdemo/se11_http/http/slog.cpp                                                     |  249 +++
 CppCourses/Cppdemo/se11_http/http/socket.cpp                                                   | 2681 +++++++++++++++++++++++++++++
 CppCourses/Cppdemo/se11_http/http/socketport.cpp                                               |  688 ++++++++
 CppCourses/Cppdemo/se11_http/http/strchar.cpp                                                  |  244 +++
 CppCourses/Cppdemo/se11_http/http/systime.cpp                                                  |   34 +
 CppCourses/Cppdemo/se11_http/http/thread.cpp                                                   |  964 +++++++++++
 CppCourses/Cppdemo/se11_http/http/threadkey.cpp                                                |   74 +
 CppCourses/Cppdemo/se11_http/http/timerport.cpp                                                |   76 +
 CppCourses/Cppdemo/se11_http/httpassist/conf/mimetype.conf                                     |  371 ++++
 CppCourses/Cppdemo/se11_http/httpassist/index.html                                             |   30 +
 CppCourses/Cppdemo/se11_http/httpassist/index_files/Thumbs.db                                  |  Bin 0 -> 5120 bytes
 CppCourses/Cppdemo/se11_http/httpassist/index_files/image001.gif                               |  Bin 0 -> 2072 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/CHANGES                                                   | 1672 ++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/FAQ                                                       |  178 ++
 CppCourses/Cppdemo/se12_snmp/agent++/INSTALL                                                   |   69 +
 CppCourses/Cppdemo/se12_snmp/agent++/LICENSE                                                   |   83 +
 CppCourses/Cppdemo/se12_snmp/agent++/README                                                    |   55 +
 CppCourses/Cppdemo/se12_snmp/agent++/README.SNMP++                                             |   24 +
 CppCourses/Cppdemo/se12_snmp/agent++/TODO                                                      |   11 +
 CppCourses/Cppdemo/se12_snmp/agent++/agent_pp/StdAfx.h                                         |  113 ++
 CppCourses/Cppdemo/se12_snmp/agent++/agent_pp/agent_pp.cpp                                     |  102 ++
 CppCourses/Cppdemo/se12_snmp/agent++/agent_pp/agent_pp.h                                       |  188 +++
 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/agent/src/Makefile.linux                         |  100 ++
 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/agent/src/Makefile.solaris                       |  101 ++
 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/agent/src/agent.cpp                              |  474 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/agent/src/common.mk                              |  143 ++
 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/simagent/src/Makefile.linux                      |  100 ++
 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/simagent/src/Makefile.solaris                    |  101 ++
 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/simagent/src/agent.cpp                           |  549 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/simagent/src/common.mk                           |  143 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/List_8h-source.html                              | 1098 ++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/List_8h.html                                     |   69 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/WIN32DLL_8h-source.html                          |  143 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/WIN32DLL_8h.html                                 |  271 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agent++_8h-source.html                           |  238 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agent++_8h.html                                  |  538 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agentpp__config__mib_8h-source.html              |  447 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agentpp__config__mib_8h.html                     |  865 ++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agentpp__simulation__mib_8h-source.html          |  181 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agentpp__simulation__mib_8h.html                 |  107 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/annotated.html                                   |  172 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/avl__map_8h-source.html                          |  251 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/avl__map_8h.html                                 |   76 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLog-members.html                       |   27 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLog.html                               |  515 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLog.png                                |  Bin 0 -> 388 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLogImpl-members.html                   |   35 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLogImpl.html                           |  458 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLogImpl.png                            |  Bin 0 -> 384 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentTools-members.html                     |   16 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentTools.html                             |  107 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classArray-members.html                          |   41 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classArray.html                                  | 1140 +++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classArray.png                                   |  Bin 0 -> 439 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classArrayCursor-members.html                    |   27 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classArrayCursor.html                            |  462 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classDateAndTime-members.html                    |  113 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classDateAndTime.html                            |  303 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classDateAndTime.png                             |  Bin 0 -> 737 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classDefaultLog-members.html                     |   23 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classDefaultLog.html                             |  324 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classInformInfo-members.html                     |   20 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classInformInfo.html                             |  202 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classList-members.html                           |   39 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classList.html                                   | 1047 ++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classListCursor-members.html                     |   29 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classListCursor.html                             |  539 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classListItem-members.html                       |   18 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classListItem.html                               |  159 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLock-members.html                           |   18 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLock.html                                   |  178 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntry-members.html                       |   27 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntry.html                               |  499 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntry.png                                |  Bin 0 -> 381 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntryImpl-members.html                   |   30 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntryImpl.html                           |  215 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntryImpl.png                            |  Bin 0 -> 375 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMib-members.html                            |   71 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMib.html                                    | 2315 +++++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMib.png                                     |  Bin 0 -> 289 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibComplexEntry-members.html                |   73 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibComplexEntry.html                        |  834 +++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibComplexEntry.png                         |  Bin 0 -> 840 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigBER-members.html                   |   18 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigBER.html                           |  207 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigBER.png                            |  Bin 0 -> 428 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigFormat-members.html                |   17 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigFormat.html                        |  176 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigFormat.png                         |  Bin 0 -> 437 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibContext-members.html                     |   58 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibContext.html                             | 1096 ++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibContext.png                              |  Bin 0 -> 541 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibEntry-members.html                       |   69 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibEntry.html                               | 1651 ++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibEntry.png                                |  Bin 0 -> 24380 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibGroup-members.html                       |   83 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibGroup.html                               |  669 ++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibGroup.png                                |  Bin 0 -> 3034 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibIIsnmpCounters-members.html              |   75 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibIIsnmpCounters.html                      | 1850 ++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibLeaf-members.html                        |  110 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibLeaf.html                                | 2174 ++++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibLeaf.png                                 |  Bin 0 -> 16414 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibMethodCall-members.html                  |   19 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibMethodCall.html                          |  173 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibProxy-members.html                       |   84 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibProxy.html                               |  987 +++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibProxy.png                                |  Bin 0 -> 644 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticEntry-members.html                 |   41 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticEntry.html                         |  170 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticEntry.png                          |  Bin 0 -> 355 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticTable-members.html                 |   79 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticTable.html                         |  489 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticTable.png                          |  Bin 0 -> 815 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTable-members.html                       |  142 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTable.html                               | 3632 +++++++++++++++++++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTable.png                                |  Bin 0 -> 6661 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableRow-members.html                    |   52 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableRow.html                            | 1422 ++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableSizePolicy-members.html             |   25 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableSizePolicy.html                     |  422 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableSizePolicy.png                      |  Bin 0 -> 456 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableVoter-members.html                  |   17 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableVoter.html                          |  190 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableVoter.png                           |  Bin 0 -> 5887 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTask-members.html                        |   20 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTask.html                                |  160 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTask.png                                 |  Bin 0 -> 332 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationOriginator-members.html         |   27 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationOriginator.html                 |  609 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationOriginator.png                  |  Bin 0 -> 475 bytes
 .../agent++/doc/html/classNotificationOriginator_1_1NotificationOriginatorParams-members.html  |   26 +
 .../agent++/doc/html/classNotificationOriginator_1_1NotificationOriginatorParams.html          |  352 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationSender-members.html             |   17 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationSender.html                     |  179 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationSender.png                      |  Bin 0 -> 483 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationType-members.html               |   17 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationType.html                       |  158 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOctetStrMinMax-members.html                 |  113 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOctetStrMinMax.html                         |  359 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOctetStrMinMax.png                          |  Bin 0 -> 951 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidList-members.html                        |   35 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidList.html                                |  743 ++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidListCursor-members.html                  |   27 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidListCursor.html                          |  463 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidx-members.html                           |   42 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidx.html                                   | 1102 ++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrAVLMap-members.html          |   47 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrAVLMap.html                  |  790 +++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrAVLMap.png                   |  Bin 0 -> 548 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrMap-members.html             |   33 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrMap.html                     |  618 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrMap.png                      |  Bin 0 -> 554 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrAVLMap-members.html       |   47 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrAVLMap.html               |  790 +++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrAVLMap.png                |  Bin 0 -> 619 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrMap-members.html          |   33 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrMap.html                  |  618 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrMap.png                   |  Bin 0 -> 629 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxRange-members.html                      |   30 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxRange.html                              |  614 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOpaque-members.html                         |   21 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOpaque.html                                 |  257 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedArray-members.html                   |   45 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedArray.html                           |  211 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedArray.png                            |  Bin 0 -> 433 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedList-members.html                    |   31 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedList.html                            |  613 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedListCursor-members.html              |   27 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedListCursor.html                      |  469 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classPdux-members.html                           |   31 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classPdux.html                                   |  609 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classQueuedThreadPool-members.html               |   61 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classQueuedThreadPool.html                       |  338 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classQueuedThreadPool.png                        |  Bin 0 -> 992 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRequest-members.html                        |   82 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRequest.html                                | 2347 ++++++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRequestList-members.html                    |   57 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRequestList.html                            | 1094 ++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRequestList.png                             |  Bin 0 -> 546 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRunnable-members.html                       |   17 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRunnable.html                               |  139 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRunnable.png                                |  Bin 0 -> 896 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMib-members.html                         |   72 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMib.html                                 |  104 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMib.png                                  |  Bin 0 -> 285 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibLeaf-members.html                     |  118 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibLeaf.html                             |  519 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibLeaf.png                              |  Bin 0 -> 905 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibTable-members.html                    |  142 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibTable.html                            |  161 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibTable.png                             |  Bin 0 -> 998 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimRowStatus-members.html                   |  117 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimRowStatus.html                           |  217 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimRowStatus.png                            |  Bin 0 -> 902 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSingleThreadObject-members.html             |   31 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSingleThreadObject.html                     |   88 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSingleThreadObject.png                      |  Bin 0 -> 619 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpAdminString-members.html                |  117 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpAdminString.html                        |  350 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpAdminString.png                         |  Bin 0 -> 928 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpDisplayString-members.html              |  114 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpDisplayString.html                      |  450 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpDisplayString.png                       |  Bin 0 -> 971 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpEngineID-members.html                   |  113 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpEngineID.html                           |  386 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpEngineID.png                            |  Bin 0 -> 759 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpInt32MinMax-members.html                |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpInt32MinMax.html                        |  327 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpInt32MinMax.png                         |  Bin 0 -> 2230 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpMessageProcessingModel-members.html     |  114 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpMessageProcessingModel.html             |  175 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpMessageProcessingModel.png              |  Bin 0 -> 1198 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpRequest-members.html                    |   29 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpRequest.html                            |  882 ++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityLevel-members.html              |  114 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityLevel.html                      |  163 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityLevel.png                       |  Bin 0 -> 972 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityModel-members.html              |  114 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityModel.html                      |  173 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityModel.png                       |  Bin 0 -> 978 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagList-members.html                    |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagList.html                            |  276 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagList.png                             |  Bin 0 -> 750 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagValue-members.html                   |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagValue.html                           |  328 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagValue.png                            |  Bin 0 -> 769 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnavailableContexts-members.html        |  111 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnavailableContexts.html                |  121 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnavailableContexts.png                 |  Bin 0 -> 924 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnknownContexts-members.html            |  111 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnknownContexts.html                    |  121 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnknownContexts.png                     |  Bin 0 -> 897 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpx-members.html                          |   22 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpx.html                                  |  413 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageTable-members.html                   |  150 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageTable.html                           |  545 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageTable.png                            |  Bin 0 -> 3642 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageType-members.html                    |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageType.html                            |  278 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageType.png                             |  Bin 0 -> 754 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSynchronized-members.html                   |   23 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSynchronized.html                           |  419 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSynchronized.png                            |  Bin 0 -> 32360 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTaskManager-members.html                    |   37 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTaskManager.html                            |  429 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTaskManager.png                             |  Bin 0 -> 533 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTestAndIncr-members.html                    |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTestAndIncr.html                            |  342 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTestAndIncr.png                             |  Bin 0 -> 729 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThread-members.html                         |   39 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThread.html                                 |  536 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThread.png                                  |  Bin 0 -> 689 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadList-members.html                     |   30 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadList.html                             |  236 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadList.png                              |  Bin 0 -> 381 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadManager-members.html                  |   29 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadManager.html                          |  313 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadManager.png                           |  Bin 0 -> 25086 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadPool-members.html                     |   33 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadPool.html                             |  383 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadPool.png                              |  Bin 0 -> 545 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadSynchronize-members.html              |   17 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadSynchronize.html                      |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStamp-members.html                      |  111 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStamp.html                              |  230 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStamp.png                               |  Bin 0 -> 717 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStampTable-members.html                 |  144 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStampTable.html                         |  311 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStampTable.png                          |  Bin 0 -> 1175 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimer-members.html                          |   25 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimer.html                                  |  346 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacm-members.html                           |   33 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacm.html                                   |  820 +++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTable-members.html                |  154 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTable.html                        |  481 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTable.png                         |  Bin 0 -> 1225 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTableStatus-members.html          |  118 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTableStatus.html                  |  164 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTableStatus.png                   |  Bin 0 -> 1081 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmContextTable-members.html               |  145 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmContextTable.html                       |  185 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmContextTable.png                        |  Bin 0 -> 1094 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmMIB-members.html                        |   83 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmMIB.html                                |   61 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmMIB.png                                 |  Bin 0 -> 738 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmSecurityToGroupTable-members.html       |  154 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmSecurityToGroupTable.html               |  425 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmSecurityToGroupTable.png                |  Bin 0 -> 1503 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTable-members.html        |  158 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTable.html                |  850 ++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTable.png                 |  Bin 0 -> 1486 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTableStatus-members.html  |  118 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTableStatus.html          |  206 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTableStatus.png           |  Bin 0 -> 1203 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVbx-members.html                            |   37 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVbx.html                                    |  902 ++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVbx.png                                     |  Bin 0 -> 362 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classViewNameIndex-members.html                  |   21 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classViewNameIndex.html                          |  226 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteRow-members.html            |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteRow.html                    |  255 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteRow.png                     |  Bin 0 -> 876 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteTableContents-members.html  |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteTableContents.html          |  255 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteTableContents.png           |  Bin 0 -> 984 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimMode-members.html                 |  113 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimMode.html                         |  324 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimMode.png                          |  Bin 0 -> 782 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentpp__simulation__mib-members.html       |   85 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentpp__simulation__mib.html               |  121 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentpp__simulation__mib.png                |  Bin 0 -> 914 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classes.html                                     |   27 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysGroup-members.html                    |   83 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysGroup.html                            |   60 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysGroup.png                             |  Bin 0 -> 781 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysUpTime-members.html                   |  121 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysUpTime.html                           |  174 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysUpTime.png                            |  Bin 0 -> 847 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpEnableAuthenTraps-members.html          |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpEnableAuthenTraps.html                  |  199 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpEnableAuthenTraps.png                   |  Bin 0 -> 922 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpGroup-members.html                      |   83 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpGroup.html                              |   60 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpGroup.png                               |  Bin 0 -> 753 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInASNParseErrs-members.html             |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInASNParseErrs.html                     |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInASNParseErrs.png                      |  Bin 0 -> 895 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityNames-members.html        |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityNames.html                |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityNames.png                 |  Bin 0 -> 957 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityUses-members.html         |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityUses.html                 |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityUses.png                  |  Bin 0 -> 918 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadValues-members.html                |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadValues.html                        |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadValues.png                         |  Bin 0 -> 799 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadVersions-members.html              |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadVersions.html                      |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadVersions.png                       |  Bin 0 -> 798 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGenErrs-members.html                  |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGenErrs.html                          |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGenErrs.png                           |  Bin 0 -> 753 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetNexts-members.html                 |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetNexts.html                         |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetNexts.png                          |  Bin 0 -> 769 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetRequests-members.html              |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetRequests.html                      |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetRequests.png                       |  Bin 0 -> 821 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetResponses-members.html             |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetResponses.html                     |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetResponses.png                      |  Bin 0 -> 817 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInNoSuchNames-members.html              |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInNoSuchNames.html                      |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInNoSuchNames.png                       |  Bin 0 -> 889 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInPkts-members.html                     |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInPkts.html                             |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInPkts.png                              |  Bin 0 -> 729 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInReadOnlys-members.html                |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInReadOnlys.html                        |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInReadOnlys.png                         |  Bin 0 -> 782 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInSetRequests-members.html              |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInSetRequests.html                      |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInSetRequests.png                       |  Bin 0 -> 794 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTooBigs-members.html                  |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTooBigs.html                          |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTooBigs.png                           |  Bin 0 -> 744 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalReqVars-members.html             |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalReqVars.html                     |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalReqVars.png                      |  Bin 0 -> 821 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalSetVars-members.html             |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalSetVars.html                     |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalSetVars.png                      |  Bin 0 -> 800 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTraps-members.html                    |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTraps.html                            |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTraps.png                             |  Bin 0 -> 726 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyEntry-members.html                |  152 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyEntry.html                        |  188 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyEntry.png                         |  Bin 0 -> 1219 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterEntry-members.html          |  152 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterEntry.html                  |  193 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterEntry.png                   |  Bin 0 -> 1555 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterProfileEntry-members.html   |  151 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterProfileEntry.html           |  127 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterProfileEntry.png            |  Bin 0 -> 1515 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutBadValues-members.html               |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutBadValues.html                       |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutBadValues.png                        |  Bin 0 -> 815 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGenErrs-members.html                 |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGenErrs.html                         |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGenErrs.png                          |  Bin 0 -> 802 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetNexts-members.html                |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetNexts.html                        |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetNexts.png                         |  Bin 0 -> 791 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetRequests-members.html             |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetRequests.html                     |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetRequests.png                      |  Bin 0 -> 843 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetResponses-members.html            |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetResponses.html                    |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetResponses.png                     |  Bin 0 -> 871 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutNoSuchNames-members.html             |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutNoSuchNames.html                     |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutNoSuchNames.png                      |  Bin 0 -> 919 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutPkts-members.html                    |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutPkts.html                            |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutPkts.png                             |  Bin 0 -> 739 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutSetRequests-members.html             |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutSetRequests.html                     |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutSetRequests.png                      |  Bin 0 -> 830 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTooBigs-members.html                 |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTooBigs.html                         |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTooBigs.png                          |  Bin 0 -> 775 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTraps-members.html                   |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTraps.html                           |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTraps.png                            |  Bin 0 -> 740 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyDrops-members.html                 |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyDrops.html                         |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyDrops.png                          |  Bin 0 -> 806 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyEntry-members.html                 |  152 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyEntry.html                         |  210 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyEntry.png                          |  Bin 0 -> 1222 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpRowStatus-members.html                  |  115 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpRowStatus.html                          |  539 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpRowStatus.png                           |  Bin 0 -> 2300 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpSilentDrops-members.html                |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpSilentDrops.html                        |  148 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpSilentDrops.png                         |  Bin 0 -> 787 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrEntry-members.html            |  156 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrEntry.html                    |  441 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrEntry.png                     |  Bin 0 -> 1418 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrParams-members.html           |  110 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrParams.html                   |  231 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrParams.png                    |  Bin 0 -> 920 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTAddress-members.html         |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTAddress.html                 |  270 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTAddress.png                  |  Bin 0 -> 923 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTDomain-members.html          |  111 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTDomain.html                  |  209 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTDomain.png                   |  Bin 0 -> 937 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetParamsEntry-members.html          |  153 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetParamsEntry.html                  |  230 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetParamsEntry.png                   |  Bin 0 -> 1638 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__notification__mib-members.html        |   84 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__notification__mib.html                |   90 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__notification__mib.png                 |  Bin 0 -> 878 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__proxy__mib-members.html               |   84 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__proxy__mib.html                       |   90 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__proxy__mib.png                        |  Bin 0 -> 777 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__target__mib-members.html              |   84 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__target__mib.html                      |   90 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__target__mib.png                       |  Bin 0 -> 784 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysDescr-members.html                       |  115 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysDescr.html                               |   62 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysDescr.png                                |  Bin 0 -> 954 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysGroup-members.html                       |   83 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysGroup.html                               |   76 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysGroup.png                                |  Bin 0 -> 756 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysOREntry-members.html                     |  149 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysOREntry.html                             |  256 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysOREntry.png                              |  Bin 0 -> 1154 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysORLastChange-members.html                |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysORLastChange.html                        |  191 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysORLastChange.png                         |  Bin 0 -> 832 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysObjectID-members.html                    |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysObjectID.html                            |   61 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysObjectID.png                             |  Bin 0 -> 744 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysServices-members.html                    |  109 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysServices.html                            |   61 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysServices.png                             |  Bin 0 -> 752 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysUpTime-members.html                      |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysUpTime.html                              |  235 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysUpTime.png                               |  Bin 0 -> 736 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/deprecated.html                                  |   23 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/doxygen.css                                      |  160 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/doxygen.png                                      |  Bin 0 -> 2352 bytes
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/entry_8h-source.html                             |  118 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/entry_8h.html                                    |   45 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/files.html                                       |   54 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/functions.html                                   |  933 ++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/functions_func.html                              |  800 +++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/functions_rela.html                              |   34 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/functions_vars.html                              |  213 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals.html                                     |  421 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_defs.html                                |  363 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_enum.html                                |   22 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_eval.html                                |   34 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_func.html                                |   21 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_type.html                                |   27 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_vars.html                                |   44 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/hierarchy.html                                   |  230 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/index.html                                       |   15 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/log_8h-source.html                               |  321 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/log_8h.html                                      |  306 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/map_8h-source.html                               |  199 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/map_8h.html                                      |   76 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib_8h-source.html                               |  927 ++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib_8h.html                                      | 1029 +++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__avl__map_8h-source.html                     |  254 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__avl__map_8h.html                            |   77 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__complex__entry_8h-source.html               |  215 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__complex__entry_8h.html                      |   91 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__context_8h-source.html                      |  243 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__context_8h.html                             |  192 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__entry_8h-source.html                        |  246 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__entry_8h.html                               |  351 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__map_8h-source.html                          |  200 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__map_8h.html                                 |   75 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__policy_8h-source.html                       |  157 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__policy_8h.html                              |   30 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__proxy_8h-source.html                        |  231 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__proxy_8h.html                               |   24 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/notification__log__mib_8h-source.html            |  571 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/notification__log__mib_8h.html                   |   19 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/notification__originator_8h-source.html          |  192 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/notification__originator_8h.html                 |   99 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/oidx__defs_8h-source.html                        |  169 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/oidx__defs_8h.html                               |  259 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/oidx__ptr_8h-source.html                         |  119 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/oidx__ptr_8h.html                                |   46 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/pages.html                                       |   17 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/proxy__forwarder_8h-source.html                  |  160 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/proxy__forwarder_8h.html                         |   22 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/request_8h-source.html                           |  411 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/request_8h.html                                  |  256 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/sim__mib_8h-source.html                          |  214 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/sim__mib_8h.html                                 |   35 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__community__mib_8h-source.html              |  210 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__community__mib_8h.html                     |  409 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__counters_8h-source.html                    |  201 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__counters_8h.html                           |   50 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__group_8h-source.html                       |  525 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__group_8h.html                              |  879 ++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__notification__mib_8h-source.html           |  168 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__notification__mib_8h.html                  |   32 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__pp__ext_8h-source.html                     |  405 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__pp__ext_8h.html                            |   96 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__proxy__mib_8h-source.html                  |  158 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__proxy__mib_8h.html                         |  292 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__request_8h-source.html                     |  185 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__request_8h.html                            |  102 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__target__mib_8h-source.html                 |  225 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__target__mib_8h.html                        |   38 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__textual__conventions_8h-source.html        |  407 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__textual__conventions_8h.html               |  123 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structOidxPtrEntryPtrAVLNode-members.html        |   21 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structOidxPtrEntryPtrAVLNode.html                |  226 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structOidxPtrMibEntryPtrAVLNode-members.html     |   21 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structOidxPtrMibEntryPtrAVLNode.html             |  226 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structVacmClassPointers-members.html             |   20 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structVacmClassPointers.html                     |  166 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structindex__info-members.html                   |   18 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structindex__info.html                           |  118 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structtable__size__def-members.html              |   17 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structtable__size__def.html                      |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/system__group_8h-source.html                     |  253 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/system__group_8h.html                            |  593 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/threads_8h-source.html                           |  501 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/threads_8h.html                                  |  437 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/tools_8h-source.html                             |  154 ++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/tools_8h.html                                    |   27 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/v3__mib_8h-source.html                           |  454 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/v3__mib_8h.html                                  |   19 +
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/vacm_8h-source.html                              |  362 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/vacm_8h.html                                     | 1199 +++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/vacm__class_8h-source.html                       |  226 +++
 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/vacm__class_8h.html                              |  613 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/doc_config                                                |  654 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/Makefile.linux                                   |  104 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/include/agentpp_notifytest_mib.h         |  199 +++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/include/agentpp_test_mib.h               |  564 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/include/atm_mib.h                        | 2497 +++++++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/Makefile.linux                       |   98 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/Makefile.solaris                     |  105 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/agent.cpp                            |  593 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/agentpp_notifytest_mib.cpp           |  395 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/agentpp_test_mib.cpp                 |  920 ++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/atm_mib.cpp                          | 2939 ++++++++++++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/common.mk                            |  140 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/include/cmd_exe_mib.h                |  409 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/src/Makefile.linux                   |  103 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/src/Makefile.solaris                 |  103 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/src/agent.cpp                        |  524 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/src/cmd_exe_mib.cpp                  |  759 +++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/src/common.mk                        |  139 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/dynamic_table/src/Makefile.linux                 |  100 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/dynamic_table/src/Makefile.solaris               |  101 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/dynamic_table/src/agent.cpp                      |  563 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/dynamic_table/src/common.mk                      |  139 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy/src/Makefile.linux                         |   98 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy/src/Makefile.solaris                       |  102 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy/src/common.mk                              |  139 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy/src/snmp_proxy.cpp                         |  504 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy_forwarder/src/Makefile.linux               |  100 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy_forwarder/src/Makefile.solaris             |  101 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy_forwarder/src/agent.cpp                    |  538 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy_forwarder/src/common.mk                    |  139 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy_forwarder/src/example_config.sh            |   69 +
 CppCourses/Cppdemo/se12_snmp/agent++/examples/static_table/src/Makefile.linux                  |  100 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/static_table/src/Makefile.solaris                |  101 ++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/static_table/src/agent.cpp                       |  542 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/examples/static_table/src/common.mk                       |  139 ++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/List.h                                   | 1421 ++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/WIN32DLL.h                               |  130 ++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/agent++.h                                |  225 +++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/agentpp_config_mib.h                     |  529 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/agentpp_simulation_mib.h                 |  206 +++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/avl_map.h                                |  238 +++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/entry.h                                  |  105 ++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/log.h                                    |  580 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/map.h                                    |  186 ++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib.h                                    | 3115 ++++++++++++++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_avl_map.h                            |  241 +++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_complex_entry.h                      |  441 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_context.h                            |  567 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_entry.h                              |  435 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_map.h                                |  187 ++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_policy.h                             |  199 +++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_proxy.h                              |  408 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/notification_log_mib.h                   |  742 ++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/notification_originator.h                |  311 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/oidx_defs.h                              |  156 ++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/oidx_ptr.h                               |  106 ++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/proxy_forwarder.h                        |  188 +++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/request.h                                | 1016 +++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/sim_mib.h                                |  313 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_community_mib.h                     |  378 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_counters.h                          |  188 +++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_group.h                             |  527 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_notification_mib.h                  |  365 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_pp_ext.h                            |  905 ++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_proxy_mib.h                         |  251 +++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_request.h                           |  212 +++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_target_mib.h                        |  496 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_textual_conventions.h               | 1361 +++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/system_group.h                           |  264 +++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/threads.h                                |  910 ++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/tools.h                                  |  154 ++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/v3_mib.h                                 |  441 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/vacm.h                                   |  349 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/vacm_class.h                             |  220 +++
 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-AGENTX-MIB.txt                               |  185 ++
 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-BUILTIN-CAP.txt                              |  263 +++
 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-CONFIG-MIB.txt                               |  403 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-GLOBAL-REG.txt                               |   80 +
 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-MIBEXPLORER-MIB.txt                          |  232 +++
 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-NOTIFYTEST-MIB.txt                           |   99 ++
 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-SIMULATION-MIB.txt                           |  124 ++
 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-TEST-MIB.txt                                 |  319 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/mibs/COMMAND-EXECUTION-MIB.txt                            |  357 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.aix5                                         |  108 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.bcc                                          |  196 +++
 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.cygwin                                       |  107 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.dunix                                        |  106 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.hpux11                                       |  106 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.linux                                        |  106 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.solaris                                      |  108 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/agentpp_config_mib.cpp                                |  998 +++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/agentpp_simulation_mib.cpp                            |  357 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/avl_map.cpp                                           |  737 ++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/common.mk                                             |  164 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/log.cpp                                               |  420 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/map.cpp                                               |  161 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/mib.cpp                                               | 4083 ++++++++++++++++++++++++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_avl_map.cpp                                       |  734 ++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_complex_entry.cpp                                 |  284 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_context.cpp                                       |  535 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_entry.cpp                                         |  342 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_map.cpp                                           |  158 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_policy.cpp                                        |  177 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_proxy.cpp                                         |  754 +++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/notification_log_mib.cpp                              | 1707 +++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/notification_originator.cpp                           |  595 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/proxy_forwarder.cpp                                   |  446 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/request.cpp                                           | 1658 ++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/sim_mib.cpp                                           |  262 +++
 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_community_mib.cpp                                |  539 ++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_counters.cpp                                     |  112 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_group.cpp                                        |  351 ++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_notification_mib.cpp                             |  384 +++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_pp_ext.cpp                                       | 1679 ++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_proxy_mib.cpp                                    |  160 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_request.cpp                                      |  572 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_target_mib.cpp                                   |  722 ++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_textual_conventions.cpp                          |  903 ++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/system_group.cpp                                      |  252 +++
 CppCourses/Cppdemo/se12_snmp/agent++/src/threads.cpp                                           | 1038 ++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/tools.cpp                                             |  166 ++
 CppCourses/Cppdemo/se12_snmp/agent++/src/v3_mib.cpp                                            | 1648 ++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/src/vacm.cpp                                              | 1142 +++++++++++++
 CppCourses/Cppdemo/se12_snmp/agent++/tools/agent_copy/src/Makefile.hpux11                      |  106 ++
 CppCourses/Cppdemo/se12_snmp/agent++/tools/agent_copy/src/Makefile.linux                       |  100 ++
 CppCourses/Cppdemo/se12_snmp/agent++/tools/agent_copy/src/Makefile.solaris                     |  101 ++
 CppCourses/Cppdemo/se12_snmp/agent++/tools/agent_copy/src/agent_copy.cpp                       |  623 +++++++
 CppCourses/Cppdemo/se12_snmp/agent++/tools/agent_copy/src/common.mk                            |  139 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/.cvsignore                                                 |    2 +
 CppCourses/Cppdemo/se12_snmp/snmp++/CHANGES.snmp++v3                                           |  892 ++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/DialogAddUser.ui                                 |   75 +
 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/MainWindow.cpp                                   |  539 ++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/MainWindow.h                                     |   60 +
 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/MainWindowPrivate.ui                             |  548 ++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/MainWindowPrivate.ui.h                           |   99 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/Properties.ui                                    |  364 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/Properties.ui.h                                  |  264 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/QtExample.pro                                    |   26 +
 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/README                                           |   11 +
 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/main.cpp                                         |   43 +
 CppCourses/Cppdemo/se12_snmp/snmp++/README.v3                                                  |   35 +
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/Makefile.bcc                               |  119 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/Makefile.dunix                             |   58 +
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/Makefile.linux                             |   61 +
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/Makefile.solaris                           |   59 +
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/common.mk                                  |  178 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/receive_trap.cpp                           |  201 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpBulk.cpp                               |  398 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpDiscover.cpp                           |  194 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpGet.cpp                                |  376 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpInform.cpp                             |  381 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpNext.cpp                               |  380 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpNextAsync.cpp                          |  404 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpPasswd.cpp                             |  393 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpSet.cpp                                |  577 +++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpTraps.cpp                              |  344 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpWalk.cpp                               |  408 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpWalkThreads.cpp                        |  462 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/test_app.cpp                               |  192 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/doc_config                                                 | 1104 ++++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/address.h                                  | 1148 +++++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/asn1.h                                     |  448 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/auth_priv.h                                |  872 ++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/collect.h                                  |  106 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/collect1.h                                 |  351 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/collect2.h                                 |  140 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/config_snmp_pp.h                           |  226 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/counter.h                                  |  154 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/ctr64.h                                    |  334 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/eventlist.h                                |  204 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/eventlistholder.h                          |  166 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/gauge.h                                    |  159 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/idea.h                                     |  165 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/integer.h                                  |  294 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/log.h                                      |  520 ++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/md5.h                                      |  128 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/mp_v3.h                                    |  621 +++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/msec.h                                     |  190 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/msgqueue.h                                 |  236 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/notifyqueue.h                              |  212 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/octet.h                                    |  470 ++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/oid.h                                      |  447 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/oid_def.h                                  |  127 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/pdu.h                                      |  531 ++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/reentrant.h                                |   89 +
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/sha.h                                      |   70 +
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/smi.h                                      |  243 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/smival.h                                   |  185 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/snmp_pp.h                                  |   88 +
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/snmperrs.h                                 |  283 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/snmpmsg.h                                  |  178 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/target.h                                   |  676 ++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/timetick.h                                 |  176 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/userdefined.h                              |  213 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/usertimeout.h                              |  203 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/usm_v3.h                                   | 1058 ++++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/uxsnmp.h                                   |  671 ++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/v3.h                                       |  284 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/vb.h                                       |  396 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/readme.txt                                                 |  123 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/snmp_pp/StdAfx.h                                           |   52 +
 CppCourses/Cppdemo/se12_snmp/snmp++/snmp_pp/snmp_pp.cpp                                        |   41 +
 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.aix5                                          |   48 +
 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.bcc                                           |  124 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.dunix                                         |   48 +
 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.gcc_solaris                                   |   44 +
 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.hpux11                                        |   44 +
 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.linux                                         |   48 +
 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.solaris                                       |   44 +
 CppCourses/Cppdemo/se12_snmp/snmp++/src/address.cpp                                            | 2582 ++++++++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/asn1.cpp                                               | 2088 +++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/auth_priv.cpp                                          | 2086 +++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/collect.cpp                                            |  352 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/common.mk                                              |  137 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/counter.cpp                                            |  109 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/ctr64.cpp                                              |  317 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/eventlist.cpp                                          |  229 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/eventlistholder.cpp                                    |  471 ++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/gauge.cpp                                              |   83 +
 CppCourses/Cppdemo/se12_snmp/snmp++/src/idea.cpp                                               |  274 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/integer.cpp                                            |  267 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/log.cpp                                                |  367 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/md5c.cpp                                               |  364 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/mp_v3.cpp                                              | 1451 ++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/msec.cpp                                               |  280 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/msgqueue.cpp                                           |  608 +++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/notifyqueue.cpp                                        |  628 +++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/octet.cpp                                              |  846 ++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/oid.cpp                                                |  706 ++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/pdu.cpp                                                |  528 ++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/reentrant.cpp                                          |   93 +
 CppCourses/Cppdemo/se12_snmp/snmp++/src/sha.cpp                                                |  290 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/snmpmsg.cpp                                            |  800 +++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/target.cpp                                             |  418 +++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/timetick.cpp                                           |  145 ++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/userdefined.cpp                                        |  263 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/usertimeout.cpp                                        |  275 +++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/usm_v3.cpp                                             | 4221 ++++++++++++++++++++++++++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/uxsnmp.cpp                                             | 2209 ++++++++++++++++++++++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/v3.cpp                                                 |  366 ++++
 CppCourses/Cppdemo/se12_snmp/snmp++/src/vb.cpp                                                 |  377 +++++
 CppCourses/cpp11_http.rar                                                                      |  Bin 0 -> 128940 bytes
 CppCourses/cpp11_http/cpp11_http.pdf                                                           |  Bin 0 -> 43421 bytes
 CppCourses/cpp11_http/http.tar.gz                                                              |  Bin 0 -> 77301 bytes
 CppCourses/cpp11_http/http_dg.pdf                                                              |  Bin 0 -> 23542 bytes
 CppCourses/cpp11_http/httpasist.zip                                                            |  Bin 0 -> 5787 bytes
 CppCourses/cpp12/cpp12_snmp.pdf                                                                |  Bin 0 -> 182690 bytes
 CppCourses/cpp12/rfc1213.txt                                                                   | 3922 ++++++++++++++++++++++++++++++++++++++++++
 CppCourses/cpp12/rfc2578.txt                                                                   | 2540 ++++++++++++++++++++++++++++
 CppCourses/cpp12/rfc2579.txt                                                                   | 1532 +++++++++++++++++
 CppCourses/cpp12/snmp++.pdf                                                                    |  Bin 0 -> 41478 bytes
 CppCourses/cpp12_code.rar                                                                      |  Bin 0 -> 1416771 bytes
 CppCourses/cpp5.rar                                                                            |  Bin 0 -> 59245 bytes
 CppCourses/cpp5_new/cpp5_iostream.pdf                                                          |  Bin 0 -> 145093 bytes
 CppCourses/cpp5_new/hw_slog.tar.gz                                                             |  Bin 0 -> 2495 bytes
 CppCourses/cpp5_new/s5.zip                                                                     |  Bin 0 -> 9108 bytes
 CppCourses/cpp6/cpp6_ipc.pdf                                                                   |  Bin 0 -> 81622 bytes
 CppCourses/cpp6/cpp6_process.pdf                                                               |  Bin 0 -> 78068 bytes
 CppCourses/cpp6/s6.zip                                                                         |  Bin 0 -> 32368 bytes
 CppCourses/cpp7/cpp7_pthread.pdf                                                               |  Bin 0 -> 123534 bytes
 CppCourses/cpp7/s7.zip                                                                         |  Bin 0 -> 35305 bytes
 CppCourses/cpp7/thr_hw.rar                                                                     |  Bin 0 -> 97096 bytes
 CppCourses/cpp8/cpp8_socket.pdf                                                                |  Bin 0 -> 257854 bytes
 CppCourses/cpp8/s8.zip                                                                         |  Bin 0 -> 27935 bytes
 CppCourses/cpp9/cpp9_stl1.pdf                                                                  |  Bin 0 -> 112428 bytes
 CppCourses/cpp9/stlnew.zip                                                                     |  Bin 0 -> 9307 bytes
 CppCourses/cpp_homework.rar                                                                    |  Bin 0 -> 3723306 bytes
 CppCourses/cpp_homework/bouml-guide.pdf                                                        |  Bin 0 -> 389089 bytes
 CppCourses/cpp_homework/cpp1_hw.pdf                                                            |  Bin 0 -> 53181 bytes
 CppCourses/cpp_homework/cpp2_hw.pdf                                                            |  Bin 0 -> 50025 bytes
 CppCourses/cpp_homework/cpp3_hw.pdf                                                            |  Bin 0 -> 24313 bytes
 CppCourses/cpp_homework/cpp4_hw.pdf                                                            |  Bin 0 -> 493986 bytes
 CppCourses/cpp_homework/cpp4_hw.tar.gz                                                         |  Bin 0 -> 1334118 bytes
 CppCourses/cpp_homework/cpp5_hw.pdf                                                            |  Bin 0 -> 219697 bytes
 CppCourses/cpp_homework/cpp6_hw.pdf                                                            |  Bin 0 -> 30113 bytes
 CppCourses/cpp_homework/cpp7_hw.pdf                                                            |  Bin 0 -> 16637 bytes
 CppCourses/cpp_homework/cpp8_hw.pdf                                                            |  Bin 0 -> 18565 bytes
 CppCourses/cpp_homework/cpp_hw1-3.tar.gz                                                       |  Bin 0 -> 440859 bytes
 CppCourses/cpp_homework/cpp_hw5-8.tar.gz                                                       |  Bin 0 -> 1317715 bytes
 CppCourses/cpp_homework/cppstyle.pdf                                                           |  Bin 0 -> 236156 bytes
 CppCourses/cpp_homework/cppunit_with_eclipse.pdf                                               |  Bin 0 -> 801528 bytes
 CppCourses/cpp_homework/cxxtest-guide-3.10.1.pdf                                               |  Bin 0 -> 277071 bytes
 CppCourses/cpp_homework/cxxtest_eclipse.pdf                                                    |  Bin 0 -> 253517 bytes
 CppCourses/cpp_homework/exception_safe.pdf                                                     |  Bin 0 -> 121774 bytes
 CppCourses/cpp_homework/iterator.pdf                                                           |  Bin 0 -> 120019 bytes
 CppCourses/cpp_homework/placement_new.pdf                                                      |  Bin 0 -> 61281 bytes
 CppCourses/cpptest/cpp1.rtf                                                                    |  304 ++++
 CppCourses/cpptest/cpp1_an.rtf                                                                 |  Bin 0 -> 390 bytes
 CppCourses/cpptest/~$cpp1.rtf                                                                  |  Bin 0 -> 162 bytes
 CppCourses/hw_slog.tar.gz                                                                      |  Bin 0 -> 2495 bytes
 CppCourses/hw_sync.tar.gz                                                                      |  Bin 0 -> 4129 bytes
 CppCourses/lesson1.rar                                                                         |  Bin 0 -> 34057 bytes
 CppCourses/lesson1/lesson1/CPP.pdf                                                             |  Bin 0 -> 48343 bytes
 CppCourses/lesson1/lesson1/s1.tar.gz                                                           |  Bin 0 -> 1881 bytes
 CppCourses/lesson2.rar                                                                         |  Bin 0 -> 134126 bytes
 CppCourses/lesson2/lesson2/cpp2.rar                                                            |  Bin 0 -> 66982 bytes
 CppCourses/lesson2/lesson2/cpp2/CPP2.pdf                                                       |  Bin 0 -> 46160 bytes
 CppCourses/lesson2/lesson2/cpp2/l2.zip                                                         |  Bin 0 -> 47963 bytes
 CppCourses/lesson3.rar                                                                         |  Bin 0 -> 128006 bytes
 CppCourses/lesson3/lesson3/cpp3.rar                                                            |  Bin 0 -> 63922 bytes
 CppCourses/lesson3/lesson3/cpp3/CPP3.pdf                                                       |  Bin 0 -> 72689 bytes
 CppCourses/lesson3/lesson3/cpp3/s3.zip                                                         |  Bin 0 -> 11203 bytes
 CppCourses/lesson4.rar                                                                         |  Bin 0 -> 26211 bytes
 CppCourses/lesson4/lesson4/CPP4.ppt                                                            |  Bin 0 -> 90624 bytes
 CppCourses/lesson4/lesson4/s4.zip                                                              |  Bin 0 -> 18223 bytes
 images/Tree.png                                                                                |  Bin 0 -> 2081087 bytes
 images/cloud.jpg                                                                               |  Bin 0 -> 177509 bytes
 images/fillin                                                                                  |    1 +
 1280 files changed, 255808 insertions(+)
 create mode 100644 CppCourses/Cppdemo/l2/part1/s1/stocks.cc
 create mode 100644 CppCourses/Cppdemo/l2/part1/s2/a.out
 create mode 100644 CppCourses/Cppdemo/l2/part1/s2/stock1.cc
 create mode 100644 CppCourses/Cppdemo/l2/part1/s2/stock1.h
 create mode 100644 CppCourses/Cppdemo/l2/part1/s2/usestok1.cc
 create mode 100644 CppCourses/Cppdemo/l2/part1/s3/a.out
 create mode 100644 CppCourses/Cppdemo/l2/part1/s3/stock2.cc
 create mode 100644 CppCourses/Cppdemo/l2/part1/s3/stock2.h
 create mode 100644 CppCourses/Cppdemo/l2/part1/s3/usestok2.cc
 create mode 100644 CppCourses/Cppdemo/l2/part1/s4/stack.cc
 create mode 100644 CppCourses/Cppdemo/l2/part1/s4/stack.h
 create mode 100644 CppCourses/Cppdemo/l2/part1/s4/stacker.cc
 create mode 100644 CppCourses/Cppdemo/l2/part1/s5/use_vect.cc
 create mode 100644 CppCourses/Cppdemo/l2/part1/s5/vector1.cc
 create mode 100644 CppCourses/Cppdemo/l2/part1/s5/vector1.h
 create mode 100644 CppCourses/Cppdemo/l2/part1/s6/randwalk.cc
 create mode 100644 CppCourses/Cppdemo/l2/part1/s6/vector2.cc
 create mode 100644 CppCourses/Cppdemo/l2/part1/s6/vector2.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/n1/bankacct.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n1/bankacct.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/n1/usebank.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n2/bankacct.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n2/bankacct.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/n2/overdrft.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n2/overdrft.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/n2/useover.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n3/bankacct.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n3/bankacct.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/n3/overdrft.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n3/overdrft.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/n3/usevirt.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n4/bankacct.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n4/bankacct.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/n4/overdrft.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n4/overdrft.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/n4/usevirt.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n5/bankdyn.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/n5/bankdyn2.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n5/overdyn2.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/n5/overdyn2.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/n5/usedyn2.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s1/stone.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s1/stonewt.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s1/stonewt.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/s2/stone1.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s2/stonewt1.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s2/stonewt1.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/s3/strng1.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s3/strng1.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/s3/vegnews.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s4/problem1.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s4/strng1.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s4/strng1.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/s5/problem2.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s5/strng1.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s5/strng1.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/s6/problem3.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s6/strng1.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s6/strng1.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/s7/sayings1.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s7/strng2.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s7/strng2.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/s8/saying2.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s8/strng2.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s8/strng2.h
 create mode 100644 CppCourses/Cppdemo/l2/part2/s9/bank.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s9/queue.cc
 create mode 100644 CppCourses/Cppdemo/l2/part2/s9/queue.h
 create mode 100644 CppCourses/Cppdemo/s1/Debug/array.exe
 create mode 100644 CppCourses/Cppdemo/s1/Debug/array.ilk
 create mode 100644 CppCourses/Cppdemo/s1/Debug/array.obj
 create mode 100644 CppCourses/Cppdemo/s1/Debug/array.pch
 create mode 100644 CppCourses/Cppdemo/s1/Debug/array.pdb
 create mode 100644 CppCourses/Cppdemo/s1/Debug/literal.exe
 create mode 100644 CppCourses/Cppdemo/s1/Debug/literal.ilk
 create mode 100644 CppCourses/Cppdemo/s1/Debug/literal.obj
 create mode 100644 CppCourses/Cppdemo/s1/Debug/literal.pch
 create mode 100644 CppCourses/Cppdemo/s1/Debug/literal.pdb
 create mode 100644 CppCourses/Cppdemo/s1/Debug/return_ref.exe
 create mode 100644 CppCourses/Cppdemo/s1/Debug/return_ref.ilk
 create mode 100644 CppCourses/Cppdemo/s1/Debug/return_ref.obj
 create mode 100644 CppCourses/Cppdemo/s1/Debug/return_ref.pch
 create mode 100644 CppCourses/Cppdemo/s1/Debug/return_ref.pdb
 create mode 100644 CppCourses/Cppdemo/s1/Debug/sign.exe
 create mode 100644 CppCourses/Cppdemo/s1/Debug/sign.ilk
 create mode 100644 CppCourses/Cppdemo/s1/Debug/sign.obj
 create mode 100644 CppCourses/Cppdemo/s1/Debug/sign.pch
 create mode 100644 CppCourses/Cppdemo/s1/Debug/sign.pdb
 create mode 100644 CppCourses/Cppdemo/s1/Debug/vc60.idb
 create mode 100644 CppCourses/Cppdemo/s1/Debug/vc60.pdb
 create mode 100644 CppCourses/Cppdemo/s1/array.cpp
 create mode 100644 CppCourses/Cppdemo/s1/array.dsp
 create mode 100644 CppCourses/Cppdemo/s1/array.dsw
 create mode 100644 CppCourses/Cppdemo/s1/array.ncb
 create mode 100644 CppCourses/Cppdemo/s1/array.opt
 create mode 100644 CppCourses/Cppdemo/s1/array.plg
 create mode 100644 CppCourses/Cppdemo/s1/defaultparm.cpp
 create mode 100644 CppCourses/Cppdemo/s1/literal.cpp
 create mode 100644 CppCourses/Cppdemo/s1/literal.dsp
 create mode 100644 CppCourses/Cppdemo/s1/literal.dsw
 create mode 100644 CppCourses/Cppdemo/s1/literal.ncb
 create mode 100644 CppCourses/Cppdemo/s1/literal.opt
 create mode 100644 CppCourses/Cppdemo/s1/literal.plg
 create mode 100644 CppCourses/Cppdemo/s1/overload.cpp
 create mode 100644 CppCourses/Cppdemo/s1/return_ref.cpp
 create mode 100644 CppCourses/Cppdemo/s1/return_ref.dsp
 create mode 100644 CppCourses/Cppdemo/s1/return_ref.dsw
 create mode 100644 CppCourses/Cppdemo/s1/return_ref.ncb
 create mode 100644 CppCourses/Cppdemo/s1/return_ref.opt
 create mode 100644 CppCourses/Cppdemo/s1/return_ref.plg
 create mode 100644 CppCourses/Cppdemo/s1/sign.cpp
 create mode 100644 CppCourses/Cppdemo/s1/sign.dsp
 create mode 100644 CppCourses/Cppdemo/s1/sign.dsw
 create mode 100644 CppCourses/Cppdemo/s1/sign.ncb
 create mode 100644 CppCourses/Cppdemo/s1/sign.opt
 create mode 100644 CppCourses/Cppdemo/s1/sign.plg
 create mode 100644 CppCourses/Cppdemo/s1/string.cpp
 create mode 100644 CppCourses/Cppdemo/s1/string1.cpp
 create mode 100644 CppCourses/Cppdemo/s1/swap_ptr.cpp
 create mode 100644 CppCourses/Cppdemo/s1/swap_ref.cpp
 create mode 100644 CppCourses/Cppdemo/s1/union.cpp
 create mode 100644 CppCourses/Cppdemo/s3/nest/nested.cc
 create mode 100644 CppCourses/Cppdemo/s3/nest/queuetp.h
 create mode 100644 CppCourses/Cppdemo/s3/nest/strng2.cc
 create mode 100644 CppCourses/Cppdemo/s3/nest/strng2.h
 create mode 100644 CppCourses/Cppdemo/s3/pair/pairs.cc
 create mode 100644 CppCourses/Cppdemo/s3/temp_array/arraytp.h
 create mode 100644 CppCourses/Cppdemo/s3/temp_array/twod.cc
 create mode 100644 CppCourses/Cppdemo/s3/temp_cls/makefile
 create mode 100644 CppCourses/Cppdemo/s3/temp_cls/stacktem.cc
 create mode 100644 CppCourses/Cppdemo/s3/temp_cls/stacktp.h
 create mode 100644 CppCourses/Cppdemo/s3/temp_cls/strng2.cc
 create mode 100644 CppCourses/Cppdemo/s3/temp_cls/strng2.h
 create mode 100644 CppCourses/Cppdemo/s3/temp_friend/frnd2tmp.cpp
 create mode 100644 CppCourses/Cppdemo/s3/temp_friend/manyfrnd.cpp
 create mode 100644 CppCourses/Cppdemo/s3/temp_friend/tmp2tmp.cpp
 create mode 100644 CppCourses/Cppdemo/s3/temp_member/stacktp.h
 create mode 100644 CppCourses/Cppdemo/s3/temp_member/tempparm.cpp
 create mode 100644 CppCourses/Cppdemo/s3/temp_member/tmpmemb.cpp
 create mode 100644 CppCourses/Cppdemo/s3/temp_member/tmpmemb1.cpp
 create mode 100644 CppCourses/Cppdemo/s4/s4/auto_ptr/auto.cpp
 create mode 100644 CppCourses/Cppdemo/s4/s4/except1/error1.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/except1/error2.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/except1/error3.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/except1/error4.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/except1/error5.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/except1/exc_cls/arraydbe.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/except1/exc_cls/arraydbe.h
 create mode 100644 CppCourses/Cppdemo/s4/s4/except1/exc_cls/exceptar.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/except2/excpt_inh/arraydbe.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/except2/excpt_inh/arraydbe.h
 create mode 100644 CppCourses/Cppdemo/s4/s4/except2/excpt_inh/excptinh.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/except2/excpt_inh/limarre.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/except2/excpt_inh/limarre.h
 create mode 100644 CppCourses/Cppdemo/s4/s4/except2/new_exc/newexcp.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/friend_class/tv.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/friend_class/tv.h
 create mode 100644 CppCourses/Cppdemo/s4/s4/friend_class/use_tv.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/friend_member/tv.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/friend_member/tvfm.h
 create mode 100644 CppCourses/Cppdemo/s4/s4/friend_member/use_tv1.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/nest/nested.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/nest/queuetp.h
 create mode 100644 CppCourses/Cppdemo/s4/s4/nest/strng2.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/nest/strng2.h
 create mode 100644 CppCourses/Cppdemo/s4/s4/rtti/constcast.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/rtti/rtti1.cc
 create mode 100644 CppCourses/Cppdemo/s4/s4/rtti/rtti2.cc
 create mode 100644 CppCourses/Cppdemo/s5/iostream/fmt0_fill.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/fmt1_precise.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/fmt2_width.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/fmt3_defaults.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/fmt4_showpt.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/fmt5_setf2.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/fmt6_manip.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/fmt7_iomanip.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/fs0_binary.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/fs1_random.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/ios_checkit.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/is0_peeker.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/is0_truncate.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/is1_getfun.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/os_write.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/ss0_strin.cpp
 create mode 100644 CppCourses/Cppdemo/s5/iostream/ss1_strout.cpp
 create mode 100644 CppCourses/Cppdemo/s5/overflow.cpp
 create mode 100644 CppCourses/Cppdemo/s6/proc/clrfl.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/doatexit.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/echoall.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/echoarg.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/error.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/exec1.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/fifo1.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/fork1.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/fork2.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/ourhdr.h
 create mode 100644 CppCourses/Cppdemo/s6/proc/pipe1.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/pipe2.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/popen2.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/prexit.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/pruids.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/shell1.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/shell2.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/system.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/systest1.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/systest2.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/systest3.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/tellwait1.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/tellwait2.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/vfork1.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/vfork2.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/wait1.c
 create mode 100644 CppCourses/Cppdemo/s6/proc/zombie.c
 create mode 100644 CppCourses/Cppdemo/s6/sess/daemoninit.c
 create mode 100644 CppCourses/Cppdemo/s6/sess/error.c
 create mode 100644 CppCourses/Cppdemo/s6/sess/orphan.c
 create mode 100644 CppCourses/Cppdemo/s6/sess/ourhdr.h
 create mode 100644 CppCourses/Cppdemo/s6/sess/tdaemon2.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/client1.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/client2.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/cliserv2.h
 create mode 100644 CppCourses/Cppdemo/s6/uipc/error.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/incr1.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/incr2.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/incr2private.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/incr3.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/incr_dev_zero.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/incr_map_anon.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/semcreate.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/semgetvalue.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/sempost.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/semsysconf.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/semunlink.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/semwait.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/server1.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/server2.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/shmcreate.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/shmread.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/shmunlink.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/shmwrite.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/sleep_us.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/test1.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/test2.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/test3.c
 create mode 100644 CppCourses/Cppdemo/s6/uipc/unpipc.h
 create mode 100644 CppCourses/Cppdemo/s7/mt/alarm.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/alarm_cond.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/alarm_fork.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/alarm_mutex.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/alarm_thread.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/backoff.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/cancel.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/cancel_async.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/cancel_cleanup.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/cancel_disable.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/cancel_subcontract.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/cond.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/cond_attr.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/cond_dynamic.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/cond_static.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/errors.h
 create mode 100644 CppCourses/Cppdemo/s7/mt/hello.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/inertia.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/lifecycle.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/makefile
 create mode 100644 CppCourses/Cppdemo/s7/mt/mutex_attr.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/mutex_dynamic.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/mutex_static.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/once.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/rwlock.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/rwlock.h
 create mode 100644 CppCourses/Cppdemo/s7/mt/rwlock_main.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/rwlock_try_main.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/sched_attr.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/sched_thread.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/semaphore_signal.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/semaphore_wait.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/thread.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/thread_attr.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/thread_error.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/trylock.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/tsd_destructor.c
 create mode 100644 CppCourses/Cppdemo/s7/mt/tsd_once.c
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/Makefile
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/exception.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/friends.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/bthread.h
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/cancellation.h
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/exception.h
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/posixthread.h
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/private.h
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/slog.h
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/synchronization.h
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/systime.h
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/thread.h
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/include/threadkey.h
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/mutex.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/semaphore.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/slog.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/slogtest.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/systime.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/thread.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/thread1.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/thread2.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/thread3.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thr_hw/threadkey.cpp
 create mode 100644 CppCourses/Cppdemo/s7/thr_hw/thread_hw.pdf
 create mode 100644 CppCourses/Cppdemo/s8/Makefile
 create mode 100644 CppCourses/Cppdemo/s8/checkopts.c
 create mode 100644 CppCourses/Cppdemo/s8/daytimetcpcli.c
 create mode 100644 CppCourses/Cppdemo/s8/daytimetcpsrv.c
 create mode 100644 CppCourses/Cppdemo/s8/daytimetcpsrv1.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/Makefile
 create mode 100644 CppCourses/Cppdemo/s8/lib/error.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/isfdtype.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/readline.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/readn.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/signal.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/sock_ntop.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/sockfd_to_family.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/str_cli.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/str_echo.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/unpthread.h
 create mode 100644 CppCourses/Cppdemo/s8/lib/wraplib.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/wrappthread.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/wrapsock.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/wrapstdio.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/wrapunix.c
 create mode 100644 CppCourses/Cppdemo/s8/lib/writen.c
 create mode 100644 CppCourses/Cppdemo/s8/prdefaults.c
 create mode 100644 CppCourses/Cppdemo/s8/rcvbuf.c
 create mode 100644 CppCourses/Cppdemo/s8/rcvbufset.c
 create mode 100644 CppCourses/Cppdemo/s8/sigchldwait.c
 create mode 100644 CppCourses/Cppdemo/s8/sigchldwaitpid.c
 create mode 100644 CppCourses/Cppdemo/s8/sockopt.c
 create mode 100644 CppCourses/Cppdemo/s8/strcliselect01.c
 create mode 100644 CppCourses/Cppdemo/s8/strcliselect02.c
 create mode 100644 CppCourses/Cppdemo/s8/tcpcli01.c
 create mode 100644 CppCourses/Cppdemo/s8/tcpcli04.c
 create mode 100644 CppCourses/Cppdemo/s8/tcpcli06.c
 create mode 100644 CppCourses/Cppdemo/s8/tcpcli07.c
 create mode 100644 CppCourses/Cppdemo/s8/tcpcli08.c
 create mode 100644 CppCourses/Cppdemo/s8/tcpserv01.c
 create mode 100644 CppCourses/Cppdemo/s8/tcpserv02.c
 create mode 100644 CppCourses/Cppdemo/s8/tcpserv03.c
 create mode 100644 CppCourses/Cppdemo/s8/tcpserv04.c
 create mode 100644 CppCourses/Cppdemo/s8/tcpservpoll01.c
 create mode 100644 CppCourses/Cppdemo/s8/tcpservselect01.c
 create mode 100644 CppCourses/Cppdemo/s8/unp.h
 create mode 100644 CppCourses/Cppdemo/s9/copy.cc
 create mode 100644 CppCourses/Cppdemo/s9/copyback.cc
 create mode 100644 CppCourses/Cppdemo/s9/diff.cpp
 create mode 100644 CppCourses/Cppdemo/s9/findfirst.cc
 create mode 100644 CppCourses/Cppdemo/s9/foreach.cc
 create mode 100644 CppCourses/Cppdemo/s9/funadap.cc
 create mode 100644 CppCourses/Cppdemo/s9/heap.cc
 create mode 100644 CppCourses/Cppdemo/s9/inserts.cc
 create mode 100644 CppCourses/Cppdemo/s9/list.cc
 create mode 100644 CppCourses/Cppdemo/s9/makefile
 create mode 100644 CppCourses/Cppdemo/s9/mismatch.cc
 create mode 100644 CppCourses/Cppdemo/s9/multmap.cc
 create mode 100644 CppCourses/Cppdemo/s9/mut.cc
 create mode 100644 CppCourses/Cppdemo/s9/partialsum.cpp
 create mode 100644 CppCourses/Cppdemo/s9/plus.cpp
 create mode 100644 CppCourses/Cppdemo/s9/set.cc
 create mode 100644 CppCourses/Cppdemo/s9/setunion.cc
 create mode 100644 CppCourses/Cppdemo/s9/upper.cc
 create mode 100644 CppCourses/Cppdemo/s9/usealgo.cc
 create mode 100644 CppCourses/Cppdemo/s9/vect2.cc
 create mode 100644 CppCourses/Cppdemo/s9/vect3.cc
 create mode 100644 CppCourses/Cppdemo/se11_http/http/.httpservice.cpp.swp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/exception.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/friends.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/httpservice.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/in6addr.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/inaddr.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/address.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/bthread.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/cancellation.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/common.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/exception.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/httpservice.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/nat.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/poller.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/posixthread.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/private.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/response.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/servicepool.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/slog.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/socket.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/socketport.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/strchar.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/stringhash.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/synchronization.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/systime.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/thread.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/threadkey.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/include/timerport.h
 create mode 100644 CppCourses/Cppdemo/se11_http/http/makefile
 create mode 100644 CppCourses/Cppdemo/se11_http/http/mutex.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/peer.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/poller.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/request.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/response.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/semaphore.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/servicepool.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/slog.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/socket.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/socketport.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/strchar.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/systime.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/thread.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/threadkey.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/http/timerport.cpp
 create mode 100644 CppCourses/Cppdemo/se11_http/httpassist/conf/mimetype.conf
 create mode 100644 CppCourses/Cppdemo/se11_http/httpassist/index.html
 create mode 100644 CppCourses/Cppdemo/se11_http/httpassist/index_files/Thumbs.db
 create mode 100644 CppCourses/Cppdemo/se11_http/httpassist/index_files/image001.gif
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/CHANGES
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/FAQ
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/INSTALL
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/LICENSE
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/README
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/README.SNMP++
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/TODO
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/agent_pp/StdAfx.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/agent_pp/agent_pp.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/agent_pp/agent_pp.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/agent/src/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/agent/src/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/agent/src/agent.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/agent/src/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/simagent/src/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/simagent/src/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/simagent/src/agent.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/agentgen/simagent/src/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/List_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/List_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/WIN32DLL_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/WIN32DLL_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agent++_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agent++_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agentpp__config__mib_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agentpp__config__mib_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agentpp__simulation__mib_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/agentpp__simulation__mib_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/annotated.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/avl__map_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/avl__map_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLog-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLog.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLog.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLogImpl-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLogImpl.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentLogImpl.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentTools-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classAgentTools.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classArray-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classArray.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classArray.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classArrayCursor-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classArrayCursor.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classDateAndTime-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classDateAndTime.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classDateAndTime.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classDefaultLog-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classDefaultLog.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classInformInfo-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classInformInfo.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classList-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classList.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classListCursor-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classListCursor.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classListItem-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classListItem.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLock-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLock.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntry-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntry.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntry.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntryImpl-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntryImpl.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classLogEntryImpl.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMib-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMib.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMib.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibComplexEntry-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibComplexEntry.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibComplexEntry.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigBER-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigBER.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigBER.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigFormat-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigFormat.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibConfigFormat.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibContext-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibContext.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibContext.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibEntry-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibEntry.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibEntry.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibGroup-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibGroup.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibGroup.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibIIsnmpCounters-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibIIsnmpCounters.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibLeaf-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibLeaf.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibLeaf.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibMethodCall-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibMethodCall.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibProxy-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibProxy.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibProxy.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticEntry-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticEntry.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticEntry.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticTable-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticTable.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibStaticTable.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTable-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTable.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTable.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableRow-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableRow.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableSizePolicy-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableSizePolicy.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableSizePolicy.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableVoter-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableVoter.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTableVoter.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTask-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTask.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classMibTask.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationOriginator-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationOriginator.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationOriginator.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationOriginator_1_1NotificationOriginatorParams-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationOriginator_1_1NotificationOriginatorParams.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationSender-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationSender.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationSender.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationType-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classNotificationType.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOctetStrMinMax-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOctetStrMinMax.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOctetStrMinMax.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidList-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidList.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidListCursor-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidListCursor.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidx-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidx.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrAVLMap-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrAVLMap.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrAVLMap.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrMap-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrMap.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrEntryPtrMap.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrAVLMap-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrAVLMap.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrAVLMap.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrMap-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrMap.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxPtrMibEntryPtrMap.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxRange-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOidxRange.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOpaque-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOpaque.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedArray-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedArray.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedArray.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedList-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedList.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedListCursor-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classOrderedListCursor.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classPdux-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classPdux.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classQueuedThreadPool-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classQueuedThreadPool.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classQueuedThreadPool.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRequest-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRequest.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRequestList-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRequestList.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRequestList.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRunnable-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRunnable.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classRunnable.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMib-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMib.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMib.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibLeaf-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibLeaf.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibLeaf.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibTable-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibTable.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimMibTable.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimRowStatus-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimRowStatus.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSimRowStatus.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSingleThreadObject-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSingleThreadObject.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSingleThreadObject.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpAdminString-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpAdminString.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpAdminString.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpDisplayString-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpDisplayString.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpDisplayString.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpEngineID-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpEngineID.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpEngineID.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpInt32MinMax-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpInt32MinMax.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpInt32MinMax.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpMessageProcessingModel-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpMessageProcessingModel.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpMessageProcessingModel.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpRequest-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpRequest.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityLevel-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityLevel.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityLevel.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityModel-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityModel.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpSecurityModel.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagList-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagList.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagList.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagValue-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagValue.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpTagValue.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnavailableContexts-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnavailableContexts.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnavailableContexts.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnknownContexts-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnknownContexts.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpUnknownContexts.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpx-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSnmpx.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageTable-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageTable.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageTable.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageType-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageType.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classStorageType.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSynchronized-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSynchronized.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classSynchronized.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTaskManager-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTaskManager.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTaskManager.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTestAndIncr-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTestAndIncr.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTestAndIncr.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThread-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThread.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThread.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadList-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadList.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadList.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadManager-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadManager.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadManager.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadPool-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadPool.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadPool.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadSynchronize-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classThreadSynchronize.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStamp-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStamp.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStamp.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStampTable-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStampTable.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimeStampTable.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimer-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classTimer.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacm-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacm.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTable-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTable.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTable.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTableStatus-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTableStatus.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmAccessTableStatus.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmContextTable-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmContextTable.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmContextTable.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmMIB-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmMIB.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmMIB.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmSecurityToGroupTable-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmSecurityToGroupTable.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmSecurityToGroupTable.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTable-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTable.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTable.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTableStatus-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTableStatus.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVacmViewTreeFamilyTableStatus.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVbx-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVbx.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classVbx.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classViewNameIndex-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classViewNameIndex.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteRow-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteRow.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteRow.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteTableContents-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteTableContents.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimDeleteTableContents.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimMode-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimMode.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentppSimMode.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentpp__simulation__mib-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentpp__simulation__mib.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classagentpp__simulation__mib.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classes.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysGroup-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysGroup.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysGroup.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysUpTime-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysUpTime.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsimSysUpTime.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpEnableAuthenTraps-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpEnableAuthenTraps.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpEnableAuthenTraps.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpGroup-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpGroup.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpGroup.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInASNParseErrs-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInASNParseErrs.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInASNParseErrs.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityNames-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityNames.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityNames.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityUses-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityUses.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadCommunityUses.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadValues-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadValues.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadValues.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadVersions-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadVersions.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInBadVersions.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGenErrs-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGenErrs.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGenErrs.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetNexts-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetNexts.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetNexts.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetRequests-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetRequests.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetRequests.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetResponses-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetResponses.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInGetResponses.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInNoSuchNames-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInNoSuchNames.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInNoSuchNames.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInPkts-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInPkts.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInPkts.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInReadOnlys-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInReadOnlys.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInReadOnlys.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInSetRequests-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInSetRequests.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInSetRequests.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTooBigs-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTooBigs.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTooBigs.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalReqVars-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalReqVars.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalReqVars.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalSetVars-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalSetVars.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTotalSetVars.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTraps-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTraps.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpInTraps.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyEntry-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyEntry.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyEntry.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterEntry-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterEntry.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterEntry.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterProfileEntry-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterProfileEntry.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpNotifyFilterProfileEntry.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutBadValues-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutBadValues.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutBadValues.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGenErrs-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGenErrs.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGenErrs.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetNexts-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetNexts.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetNexts.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetRequests-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetRequests.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetRequests.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetResponses-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetResponses.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutGetResponses.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutNoSuchNames-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutNoSuchNames.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutNoSuchNames.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutPkts-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutPkts.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutPkts.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutSetRequests-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutSetRequests.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutSetRequests.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTooBigs-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTooBigs.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTooBigs.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTraps-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTraps.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpOutTraps.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyDrops-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyDrops.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyDrops.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyEntry-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyEntry.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpProxyEntry.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpRowStatus-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpRowStatus.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpRowStatus.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpSilentDrops-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpSilentDrops.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpSilentDrops.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrEntry-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrEntry.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrEntry.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrParams-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrParams.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrParams.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTAddress-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTAddress.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTAddress.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTDomain-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTDomain.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetAddrTDomain.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetParamsEntry-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetParamsEntry.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmpTargetParamsEntry.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__notification__mib-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__notification__mib.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__notification__mib.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__proxy__mib-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__proxy__mib.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__proxy__mib.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__target__mib-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__target__mib.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsnmp__target__mib.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysDescr-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysDescr.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysDescr.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysGroup-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysGroup.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysGroup.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysOREntry-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysOREntry.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysOREntry.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysORLastChange-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysORLastChange.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysORLastChange.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysObjectID-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysObjectID.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysObjectID.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysServices-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysServices.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysServices.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysUpTime-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysUpTime.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/classsysUpTime.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/deprecated.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/doxygen.css
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/doxygen.png
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/entry_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/entry_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/files.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/functions.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/functions_func.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/functions_rela.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/functions_vars.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_defs.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_enum.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_eval.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_func.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_type.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/globals_vars.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/hierarchy.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/index.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/log_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/log_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/map_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/map_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__avl__map_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__avl__map_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__complex__entry_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__complex__entry_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__context_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__context_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__entry_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__entry_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__map_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__map_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__policy_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__policy_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__proxy_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/mib__proxy_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/notification__log__mib_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/notification__log__mib_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/notification__originator_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/notification__originator_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/oidx__defs_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/oidx__defs_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/oidx__ptr_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/oidx__ptr_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/pages.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/proxy__forwarder_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/proxy__forwarder_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/request_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/request_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/sim__mib_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/sim__mib_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__community__mib_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__community__mib_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__counters_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__counters_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__group_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__group_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__notification__mib_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__notification__mib_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__pp__ext_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__pp__ext_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__proxy__mib_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__proxy__mib_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__request_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__request_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__target__mib_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__target__mib_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__textual__conventions_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/snmp__textual__conventions_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structOidxPtrEntryPtrAVLNode-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structOidxPtrEntryPtrAVLNode.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structOidxPtrMibEntryPtrAVLNode-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structOidxPtrMibEntryPtrAVLNode.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structVacmClassPointers-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structVacmClassPointers.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structindex__info-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structindex__info.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structtable__size__def-members.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/structtable__size__def.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/system__group_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/system__group_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/threads_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/threads_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/tools_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/tools_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/v3__mib_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/v3__mib_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/vacm_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/vacm_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/vacm__class_8h-source.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc/html/vacm__class_8h.html
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/doc_config
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/include/agentpp_notifytest_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/include/agentpp_test_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/include/atm_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/agent.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/agentpp_notifytest_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/agentpp_test_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/atm_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/atm_mib/src/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/include/cmd_exe_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/src/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/src/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/src/agent.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/src/cmd_exe_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/cmd_exe_mib/src/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/dynamic_table/src/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/dynamic_table/src/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/dynamic_table/src/agent.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/dynamic_table/src/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy/src/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy/src/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy/src/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy/src/snmp_proxy.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy_forwarder/src/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy_forwarder/src/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy_forwarder/src/agent.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy_forwarder/src/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/proxy_forwarder/src/example_config.sh
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/static_table/src/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/static_table/src/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/static_table/src/agent.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/examples/static_table/src/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/List.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/WIN32DLL.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/agent++.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/agentpp_config_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/agentpp_simulation_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/avl_map.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/entry.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/log.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/map.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_avl_map.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_complex_entry.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_context.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_entry.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_map.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_policy.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/mib_proxy.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/notification_log_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/notification_originator.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/oidx_defs.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/oidx_ptr.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/proxy_forwarder.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/request.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/sim_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_community_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_counters.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_group.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_notification_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_pp_ext.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_proxy_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_request.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_target_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/snmp_textual_conventions.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/system_group.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/threads.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/tools.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/v3_mib.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/vacm.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/include/agent_pp/vacm_class.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-AGENTX-MIB.txt
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-BUILTIN-CAP.txt
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-CONFIG-MIB.txt
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-GLOBAL-REG.txt
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-MIBEXPLORER-MIB.txt
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-NOTIFYTEST-MIB.txt
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-SIMULATION-MIB.txt
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/mibs/AGENTPP-TEST-MIB.txt
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/mibs/COMMAND-EXECUTION-MIB.txt
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.aix5
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.bcc
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.cygwin
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.dunix
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.hpux11
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/agentpp_config_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/agentpp_simulation_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/avl_map.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/log.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/map.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_avl_map.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_complex_entry.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_context.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_entry.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_map.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_policy.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/mib_proxy.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/notification_log_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/notification_originator.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/proxy_forwarder.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/request.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/sim_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_community_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_counters.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_group.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_notification_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_pp_ext.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_proxy_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_request.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_target_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/snmp_textual_conventions.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/system_group.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/threads.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/tools.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/v3_mib.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/src/vacm.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/tools/agent_copy/src/Makefile.hpux11
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/tools/agent_copy/src/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/tools/agent_copy/src/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/tools/agent_copy/src/agent_copy.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/agent++/tools/agent_copy/src/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/.cvsignore
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/CHANGES.snmp++v3
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/DialogAddUser.ui
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/MainWindow.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/MainWindow.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/MainWindowPrivate.ui
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/MainWindowPrivate.ui.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/Properties.ui
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/Properties.ui.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/QtExample.pro
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/README
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/QtExample/main.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/README.v3
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/Makefile.bcc
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/Makefile.dunix
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/receive_trap.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpBulk.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpDiscover.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpGet.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpInform.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpNext.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpNextAsync.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpPasswd.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpSet.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpTraps.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpWalk.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/snmpWalkThreads.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/consoleExamples/test_app.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/doc_config
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/address.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/asn1.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/auth_priv.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/collect.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/collect1.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/collect2.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/config_snmp_pp.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/counter.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/ctr64.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/eventlist.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/eventlistholder.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/gauge.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/idea.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/integer.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/log.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/md5.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/mp_v3.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/msec.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/msgqueue.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/notifyqueue.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/octet.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/oid.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/oid_def.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/pdu.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/reentrant.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/sha.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/smi.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/smival.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/snmp_pp.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/snmperrs.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/snmpmsg.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/target.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/timetick.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/userdefined.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/usertimeout.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/usm_v3.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/uxsnmp.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/v3.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/include/snmp_pp/vb.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/readme.txt
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/snmp_pp/StdAfx.h
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/snmp_pp/snmp_pp.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.aix5
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.bcc
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.dunix
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.gcc_solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.hpux11
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.linux
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/Makefile.solaris
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/address.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/asn1.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/auth_priv.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/collect.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/common.mk
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/counter.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/ctr64.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/eventlist.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/eventlistholder.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/gauge.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/idea.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/integer.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/log.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/md5c.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/mp_v3.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/msec.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/msgqueue.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/notifyqueue.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/octet.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/oid.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/pdu.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/reentrant.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/sha.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/snmpmsg.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/target.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/timetick.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/userdefined.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/usertimeout.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/usm_v3.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/uxsnmp.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/v3.cpp
 create mode 100644 CppCourses/Cppdemo/se12_snmp/snmp++/src/vb.cpp
 create mode 100644 CppCourses/cpp11_http.rar
 create mode 100644 CppCourses/cpp11_http/cpp11_http.pdf
 create mode 100644 CppCourses/cpp11_http/http.tar.gz
 create mode 100644 CppCourses/cpp11_http/http_dg.pdf
 create mode 100644 CppCourses/cpp11_http/httpasist.zip
 create mode 100644 CppCourses/cpp12/cpp12_snmp.pdf
 create mode 100644 CppCourses/cpp12/rfc1213.txt
 create mode 100644 CppCourses/cpp12/rfc2578.txt
 create mode 100644 CppCourses/cpp12/rfc2579.txt
 create mode 100644 CppCourses/cpp12/snmp++.pdf
 create mode 100644 CppCourses/cpp12_code.rar
 create mode 100644 CppCourses/cpp5.rar
 create mode 100644 CppCourses/cpp5_new/cpp5_iostream.pdf
 create mode 100644 CppCourses/cpp5_new/hw_slog.tar.gz
 create mode 100644 CppCourses/cpp5_new/s5.zip
 create mode 100644 CppCourses/cpp6/cpp6_ipc.pdf
 create mode 100644 CppCourses/cpp6/cpp6_process.pdf
 create mode 100644 CppCourses/cpp6/s6.zip
 create mode 100644 CppCourses/cpp7/cpp7_pthread.pdf
 create mode 100644 CppCourses/cpp7/s7.zip
 create mode 100644 CppCourses/cpp7/thr_hw.rar
 create mode 100644 CppCourses/cpp8/cpp8_socket.pdf
 create mode 100644 CppCourses/cpp8/s8.zip
 create mode 100644 CppCourses/cpp9/cpp9_stl1.pdf
 create mode 100644 CppCourses/cpp9/stlnew.zip
 create mode 100644 CppCourses/cpp_homework.rar
 create mode 100644 CppCourses/cpp_homework/bouml-guide.pdf
 create mode 100644 CppCourses/cpp_homework/cpp1_hw.pdf
 create mode 100644 CppCourses/cpp_homework/cpp2_hw.pdf
 create mode 100644 CppCourses/cpp_homework/cpp3_hw.pdf
 create mode 100644 CppCourses/cpp_homework/cpp4_hw.pdf
 create mode 100644 CppCourses/cpp_homework/cpp4_hw.tar.gz
 create mode 100644 CppCourses/cpp_homework/cpp5_hw.pdf
 create mode 100644 CppCourses/cpp_homework/cpp6_hw.pdf
 create mode 100644 CppCourses/cpp_homework/cpp7_hw.pdf
 create mode 100644 CppCourses/cpp_homework/cpp8_hw.pdf
 create mode 100644 CppCourses/cpp_homework/cpp_hw1-3.tar.gz
 create mode 100644 CppCourses/cpp_homework/cpp_hw5-8.tar.gz
 create mode 100644 CppCourses/cpp_homework/cppstyle.pdf
 create mode 100644 CppCourses/cpp_homework/cppunit_with_eclipse.pdf
 create mode 100644 CppCourses/cpp_homework/cxxtest-guide-3.10.1.pdf
 create mode 100644 CppCourses/cpp_homework/cxxtest_eclipse.pdf
 create mode 100644 CppCourses/cpp_homework/exception_safe.pdf
 create mode 100644 CppCourses/cpp_homework/iterator.pdf
 create mode 100644 CppCourses/cpp_homework/placement_new.pdf
 create mode 100644 CppCourses/cpptest/cpp1.rtf
 create mode 100644 CppCourses/cpptest/cpp1_an.rtf
 create mode 100644 CppCourses/cpptest/~$cpp1.rtf
 create mode 100644 CppCourses/hw_slog.tar.gz
 create mode 100644 CppCourses/hw_sync.tar.gz
 create mode 100644 CppCourses/lesson1.rar
 create mode 100644 CppCourses/lesson1/lesson1/CPP.pdf
 create mode 100644 CppCourses/lesson1/lesson1/s1.tar.gz
 create mode 100644 CppCourses/lesson2.rar
 create mode 100644 CppCourses/lesson2/lesson2/cpp2.rar
 create mode 100644 CppCourses/lesson2/lesson2/cpp2/CPP2.pdf
 create mode 100644 CppCourses/lesson2/lesson2/cpp2/l2.zip
 create mode 100644 CppCourses/lesson3.rar
 create mode 100644 CppCourses/lesson3/lesson3/cpp3.rar
 create mode 100644 CppCourses/lesson3/lesson3/cpp3/CPP3.pdf
 create mode 100644 CppCourses/lesson3/lesson3/cpp3/s3.zip
 create mode 100644 CppCourses/lesson4.rar
 create mode 100644 CppCourses/lesson4/lesson4/CPP4.ppt
 create mode 100644 CppCourses/lesson4/lesson4/s4.zip
 create mode 100644 images/Tree.png
 create mode 100644 images/cloud.jpg
 create mode 100644 images/fillin
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git status
On branch master
Your branch is ahead of 'origin/master' by 2 commits.
  (use "git push" to publish your local commits)
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	../terraform/.aws.tf.swp
	../terraform/myterraform/
	../terraform/terraform.py

nothing added to commit but untracked files present (use "git add" to track)
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ git push
Counting objects: 13, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (13/13), done.
Writing objects: 100% (13/13), 5.76 KiB | 0 bytes/s, done.
Total 13 (delta 6), reused 0 (delta 0)
remote: Resolving deltas: 100% (6/6), completed with 5 local objects.
To https://github.com/hqzhang/cloudtestbed.git
   a126d8e..46a52ca  master -> master
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed/python$ cd 
hongqizhang@hongqis-MacBook-Pro:~$ cd mytest/
hongqizhang@hongqis-MacBook-Pro:~/mytest$ ls
ansible		jenkinsparse	jenkinsparse.py	myjson		mylog
hongqizhang@hongqis-MacBook-Pro:~/mytest$ cd ..
hongqizhang@hongqis-MacBook-Pro:~$ cp mytest/ cloudtestbed/ -r
usage: cp [-R [-H | -L | -P]] [-fi | -n] [-apvX] source_file target_file
       cp [-R [-H | -L | -P]] [-fi | -n] [-apvX] source_file ... target_directory
hongqizhang@hongqis-MacBook-Pro:~$ cp -r mytest cloudtestbed/
hongqizhang@hongqis-MacBook-Pro:~$ cd cloudtestbed/
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ git add mytest/
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   mytest/ansible/hosts
	new file:   mytest/jenkinsparse
	new file:   mytest/jenkinsparse.py
	new file:   mytest/myjson
	new file:   mytest/mylog

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	terraform/.aws.tf.swp
	terraform/myterraform/
	terraform/terraform.py

hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ git add mytest/*
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   mytest/ansible/hosts
	new file:   mytest/jenkinsparse
	new file:   mytest/jenkinsparse.py
	new file:   mytest/myjson
	new file:   mytest/mylog

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	terraform/.aws.tf.swp
	terraform/myterraform/
	terraform/terraform.py

hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ git commit -a --amend
[master 4527cbb] Merge branch 'master' of https://github.com/hqzhang/cloudtestbed
 Date: Tue Oct 17 20:12:09 2017 -0700
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ git status
On branch master
Your branch and 'origin/master' have diverged,
and have 1 and 1 different commits each, respectively.
  (use "git pull" to merge the remote branch into yours)
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	terraform/.aws.tf.swp
	terraform/myterraform/
	terraform/terraform.py

nothing added to commit but untracked files present (use "git add" to track)
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ git push
To https://github.com/hqzhang/cloudtestbed.git
 ! [rejected]        master -> master (non-fast-forward)
error: failed to push some refs to 'https://github.com/hqzhang/cloudtestbed.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. Integrate the remote changes (e.g.
hint: 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ git pull
Already up-to-date!
Merge made by the 'recursive' strategy.
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ git pull
Already up-to-date.
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ git status
On branch master
Your branch is ahead of 'origin/master' by 2 commits.
  (use "git push" to publish your local commits)
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	terraform/.aws.tf.swp
	terraform/myterraform/
	terraform/terraform.py

nothing added to commit but untracked files present (use "git add" to track)
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ git push
Counting objects: 10, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (8/8), done.
Writing objects: 100% (10/10), 1.73 KiB | 0 bytes/s, done.
Total 10 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), completed with 1 local object.
To https://github.com/hqzhang/cloudtestbed.git
   46a52ca..b85d2ab  master -> master
hongqizhang@hongqis-MacBook-Pro:~/cloudtestbed$ 
  [Restored Oct 17, 2017, 8:41:24 PM]
Last login: Tue Oct 17 20:41:20 on ttys000
hongqizhang@hongqis-MBP:~/cloudtestbed$ cd ..
hongqizhang@hongqis-MBP:~$ cd mytest/
hongqizhang@hongqis-MBP:~/mytest$ ls
ansible		jenkinsparse	jenkinsparse.py	myjson		mylog
hongqizhang@hongqis-MBP:~/mytest$ ll
total 32
drwxr-xr-x   7 hongqizhang  staff   238 Oct 16 18:30 .
drwxr-xr-x+ 43 hongqizhang  staff  1462 Oct 17 20:15 ..
drwxr-xr-x   3 hongqizhang  staff   102 Aug 14 23:53 ansible
-rwxr-xr-x   1 hongqizhang  staff   657 Oct 16 18:30 jenkinsparse
-rwxr-xr-x   1 hongqizhang  staff   836 Oct 16 18:28 jenkinsparse.py
-rw-r--r--   1 hongqizhang  staff   205 Oct 13 00:12 myjson
-rw-r--r--   1 hongqizhang  staff   937 Oct 13 00:39 mylog
hongqizhang@hongqis-MBP:~/mytest$ cd ../cloudtestbed/
hongqizhang@hongqis-MBP:~/cloudtestbed$ ls
CppCourses	ansible		cmake		dockfile	java		mytest		shef		webappdb
README.md	bash		cpp		golan		makeloop	puppet		terraform
ansiable	bootstrap	dockcomp	images		my.py		python		terratest
hongqizhang@hongqis-MBP:~/cloudtestbed$ cd ..
hongqizhang@hongqis-MBP:~$ cd testbed/
hongqizhang@hongqis-MBP:~/testbed$ ls
ansiable		cmake			golan			puppet			terraform.tfstate
ansible			cpp			java			python			terratest
bash			dockcomp		makeloop		shef			webappdb
bootstrap		dockfile		my.py			terraform
hongqizhang@hongqis-MBP:~/testbed$ history
    1  vim README.md 
    2  git status
    3  git add README
    4  ls testbed/
    5  cd ..
    6  ls testbed/
    7  ls testbed/terraform/
    8  tree testbed/
    9  cd mantl/
   10  terraform
   11  terraform get
   12  vim security-setup 
   13  ./security-setup 
   14  vim security-setup 
   15  ln -sf /usr/bin/python2.7 /usr/bin/python2
   16  sudo -s
   17  sudo mkdir =p /usr/local/bin/
   18  sudo ln -s /usr/bin/python2.7 /usr/local/bin/python2
   19  vim README
   20  ./security-setup 
   21  vim ~/.aws/credentials
   22  sudo vim ~/.aws/credentials
   23  mkdir ~/.aws
   24  touch ~/.aws/credentials
   25  im ~/.aws/credentials 
   26  vim ~/.aws/credentials 
   27  cat ~/.ssh/id_rsa.pub 
   28  vim ~/.aws/credentials 
   29  vim README
   30  terraform get
   31  terraform plan
   32  fg worker-nodes
   33  ry
   34  grep: ./roles/vault/tasks: Is a directory
   35  grep: ./roles/vault/templates: Is a directory
   36  grep: ./roles/zookeeper: Is a directory
   37  grep: ./roles/zookeeper/defaults: Is a directory
   38  grep: ./roles/zookeeper/files: Is a directory
   39  grep: ./roles/zookeeper/handlers: Is a directory
   40  grep: ./roles/zookeeper/meta: Is a directory
   41  grep: ./roles/zookeeper/tasks: Is a directory
   42  grep: ./roles/zookeeper/templates: Is a directory
   43  grep: ./ssl: Is a directory
   44  grep: ./ssl/certs: Is a directory
   45  grep: ./ssl/kubernetes: Is a directory
   46  grep: ./ssl/private: Is a directory
   47  grep: ./terraform: Is a directory
   48  grep: ./terraform/aws: Is a directory
   49  ./terraform/aws/aws.tf:141:resource "aws_instance" "mi-worker-nodes" {
   50  ./terraform/aws/aws.tf:173:resource "aws_volume_attachment" "mi-worker-nodes-lvm-attachment" {
   51  ./terraform/aws/aws.tf:176:  instance_id = "${element(aws_instance.mi-worker-nodes.*.id, count.index)}"
   52  ./terraform/aws/aws.tf:492:  value = "${join(",", aws_instance.mi-worker-nodes.*.public_ip)}"
   53  grep: ./terraform/aws/iam: Is a directory
   54  grep: ./terraform/aws/instance: Is a directory
   55  grep: ./terraform/aws/route53: Is a directory
   56  grep: ./terraform/aws/route53/dns: Is a directory
   57  grep: ./terraform/aws/security_groups: Is a directory
   58  grep: ./terraform/aws/ssh: Is a directory
   59  grep: ./terraform/aws/vpc: Is a directory
   60  ./terraform/aws.sample.tf:120:module "worker-nodes" {
   61  ./terraform/aws.sample.tf:175:  worker_ips = "${module.worker-nodes.ec2_ips}"
   62  grep: ./terraform/clc: Is a directory
   63  grep: ./terraform/clc/node: Is a directory
   64  ./terraform/clc.sample.tf:41:module "worker-nodes" {
   65  grep: ./terraform/cloudflare: Is a directory
   66  grep: ./terraform/cloudflare/dns-instance: Is a directory
   67  grep: ./terraform/cloudflare/dns-roundrobin: Is a directory
   68  grep: ./terraform/digitalocean: Is a directory
   69  vim ~/.bash_profile 
   70  source ~/.bash_profile 
   71  terraform plan
   72  vim aws.tf 
   73  terraform plan
   74  vim aws.tf 
   75  terraform plan
   76  vim aws.tf 
   77  fg worker_ips
   78  find . -type f
   79  vim ~/.bash_profile 
   80  source ~/.bash_profile 
   81  fg worker_ips
   82  cd testbed/
   83  mkdir findfile
   84  cd findfile/
   85  touch test
   86  mkdir testdir
   87  touch testdir/file
   88  find . 
   89  find . -type f
   90  find . -type f | xargs grep mykey
   91  vim ~/.bash_profile 
   92  find . -type f | xargs grep -sinw --color
   93  source ~/.bash_profile 
   94  find . -type f | xargs grep -sinw --color mykey
   95  fg mykey
   96  command -v fg
   97  vim ~/.bash_profile 
   98  source ~/.bash_profile 
   99  fg mykey
  100  cd ../..
  101  terraform plan
  102  fg edge_ips
  103  vim terraform/aws/aws.tf 
  104  terraform plan
  105  fg edge_ips 
  106  vim terraform/aws/aws.tf 
  107  ll
  108  git status
  109  terraform plan
  110  fg worker_ips
  111  vim terraform/aws/route53/dns/main.tf 
  112  fg worker_ips
  113  terraform plan
  114  fg edge_ips
  115  vim terraform/aws/route53/dns/main.tf 
  116  terraform plan
  117  vim terraform/aws/route53/dns/main.tf 
  118  terraform plan
  119  fg edge_f
  120  fg edge_fqdn
  121  vim terraform/aws/route53/dns/main.tf 
  122  fg edge_fqdn
  123  terraform plan
  124  fg worker_fqdn
  125  vim terraform/aws/route53/dns/main.tf 
  126  terraform plan
  127  fg aws_route53_record.dns-wildcard
  128  fg edge_ips
  129  vim terraform/aws/route53/dns/main.tf 
  130  terraform plan
  131  terraform apply
  132  fg worker-role
  133  vim terraform/aws/iam/main.tf 
  134  terraform plan
  135  terraform apply
  136  aws iam list-instance-profiles
  137  pip install awscli
  138  sudo pip install awscli
  139  ls -al /tmp/pip-6rHPni-uninstall/System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python/six-1.4.1-py2.7.egg-info
  140  sudo ls -al /tmp/pip-6rHPni-uninstall/System/Library/Frameworks/Python.framework/Versions/2.7/Extras/lib/python/six-1.4.1-py2.7.egg-info
  141  pip install awscli --user
  142  vim README
  143  aws iam list-instance-profiles
  144  pip install awscli 
  145  awscli
  146  aws iam list-instance-profiles
  147  sudo ./awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
  148  locate awscli-bundle
  149  ll
  150  git status
  151  aws 
  152  terraform apply
  153  vim aws.tf 
  154  python --version
  155  curl "https://s3.amazonaws.com/aws-cli/awscli-bundle.zip" -o "awscli-bundle.zip"
  156  unzip awscli-bundle.zip
  157  sudo ./awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
  158  aws 
  159  vim README
  160  terraform apply
  161  aws config
  162  aws configure
  163  cat ~/.aws/credentials 
  164  aws configure
  165  cat aws.tf 
  166  aws configure
  167  aws iam list-instance-profiles
  168  aws iam delete-instance-profile --instance-profile-name mantl-control-profile
  169  aws iam delete-instance-profile --instance-profile-name mantl-worker-profile
  170  aws iam list-instance-profiles
  171  terraform apply
  172  vim README
  173  vim aws.tf 
  174  terraform plan -destroy
  175  terraform apply
  176  vim aws.tf 
  177  terraform apply
  178  ping 52.41.242.204
  179  ssh 52.41.242.20
  180  ping ec2-52-41-242-204.us-west-2.compute.amazonaws.com
  181  terraform destroy
  182  terraform apply
  183  vim README
  184  terraform destroy
  185  cat ~/et
  186  cat /etc/ansible/hosts
  187  cd ..
  188  cd mantl/
  189  ls
  190  cd testbed/
  191  ll
  192  cd ansiable/
  193  ls
  194  cd
  195  cd testbed/
  196  ll
  197  vim ansible/
  198  cd ansible/
  199  ls
  200  ll
  201  ansible all -m pin
  202  ansible all -m ping
  203  fg myserver
  204  cd ..
  205  fg myserver
  206  /etc
  207  fg myserver
  208  cd testbed/ansible/
  209  fg myserver
  210  ll
  211  touch READ
  212  cd ..
  213  cd mantl/
  214  terraform apply
  215  python2 plugins/inventory/terraform.py --hostfile
  216  vim README
  217  ansible all -m ping
  218  ll
  219  cat ~/.ansible.cfg 
  220  cat ~/mytest/ansible/hosts 
  221  ansible --help
  222  ls *.yml
  223  vim sample.yml 
  224  echo $HOST_GROUP
  225  ansible all -m ping
  226  ping mantl-control-01
  227  fg mantl-control-01
  228  ping mantl-control-01.node.hongqi.com
  229  vim terraform.tfstate
  230  mv terraform.tfstate terraform.tfstate.bk
  231  ansible all -m ping
  232  ansible all -m ping -vvv
  233  mv terraform.tfstate.bk terraform.tfstate
  234  ansible all -m ping -vvv
  235  ansible all -m ping -vvv >mylog
  236  vim mylog
  237  vim ansible.cfg 
  238  vim plugins/inventory/terraform.py 
  239  vim ansible.cfg 
  240  python plugins/inventory/terraform.py 
  241  vim README
  242  python plugins/inventory/terraform.py --hostfile
  243  python plugins/inventory/terraform.py --host
  244  python plugins/inventory/terraform.py --list
  245  vim README
  246  copy sample.yml mantl.yml
  247  cp sample.yml mantl.yml
  248  vim mantl.yml 
  249  vim README
  250  ansible-playbook -e @security.yml mantl.yml
  251  terraform destroy
  252  vim README
  253  cd ..
  254  cd testbed/
  255  ls
  256  cd terraform/
  257  ls
  258  touch README
  259  vim README 
  260  touch my.tf
  261  vim my.tf 
  262  terraform get
  263  terraform plan
  264  terraform apply
  265  vim ~/mantl/aws.tf 
  266  vim my.tf 
  267  cp -r ~/mantl/aws.tf 
  268  cp -r ~/mantl/aws.tf .
  269  cp -r ~/mantl/terraform .
  270  ls
  271  ll
  272  rm my.tf 
  273  terraform plan
  274  terraform get
  275  terraform plan
  276  vim aws.tf 
  277  terraform plan
  278  ll
  279  terraform apply
  280  terraform destroy
  281  cd ..
  282  mkdir terratest
  283  cd terratest/
  284  touch my.tf
  285  vim my.tf 
  286  terraform plan
  287  terraform apply
  288  cd ..
  289  vim terraform/
  290  cd terraform/
  291  ll
  292  vim aws.tf 
  293  cd terraform/aws/instance/
  294  ll
  295  vim main.tf 
  296  cd ../..
  297  cd ..
  298  vim aws.tf 
  299  terraform plan
  300  vim aws.tf 
  301  terraform plan
  302  vim terraform/aws/instance/main.tf 
  303  vim aws.tf 
  304  terraform plan
  305  vim terraform/aws/instance/main.tf 
  306  vim aws.tf 
  307  terraform plan
  308  vim terraform/aws/instance/main.tf 
  309  vim aws.tf 
  310  vim terraform/aws/instance/main.tf 
  311  vim aws.tf 
  312  terraform plan
  313  vim aws.tf 
  314  terraform plan
  315  vim aws.tf 
  316  terraform plan
  317  vim terraform/aws/instance/main.tf 
  318  vim aws.tf 
  319  terraform plan
  320  vim aws.tf 
  321  terraform plan
  322  vim aws.tf 
  323  terraform plan
  324  vim aws.tf 
  325  vim terraform/aws/instance/main.tf 
  326  vim aws.tf 
  327  terraform plan
  328  vim aws.tf 
  329  terraform plan
  330  vim aws.tf 
  331  vim terraform/aws/instance/main.tf 
  332  vim aws.tf 
  333  terraform plan
  334  vim aws.tf 
  335  vim terraform/aws/instance/main.tf 
  336  terraform plan
  337  vim aws.tf 
  338  terraform plan
  339  vim aws.tf 
  340  terraform plan
  341  vim aws.tf 
  342  terraform plan
  343  vim aws.tf 
  344  terraform plan
  345  vim aws.tf 
  346  terraform plan
  347  vim aws.tf 
  348  vim terraform/aws/instance/main.tf 
  349  vim aws.tf 
  350  terraform plan
  351  vim aws.tf 
  352  terraform plan
  353  vim aws.tf 
  354  terraform plan
  355  vim aws.tf 
  356  terraform plan
  357  vim aws.tf 
  358  terraform plan
  359  vim aws.tf 
  360  terraform plan
  361  vim aws.tf 
  362  terraform plan
  363  vim aws.tf 
  364  terraform plan
  365  vim aws.tf 
  366  terraform plan
  367  vim aws.tf 
  368  terraform plan
  369  terraform apply
  370  cd ~/mantl/
  371  terraform destroy
  372  i-0ad6e18036fa6ca62
  373  aws ec2 describe-instance-attribute --instance-id i-0ad6e18036fa6ca62 --attribute instanceType
  374  aws ec2 describe-instance-attribute --instance-id i-0ad6e18036fa6ca62 
  375  aws ec2 describe-instance-attribute --instance-id i-0ad6e18036fa6ca62 --attribute all
  376  aws ec2 describe-addresses
  377  aws ec2 describe-instances --instance-ids i-0ad6e18036fa6ca62 
  378  aws ec2 describe-instances --instance-ids i-0ad6e18036fa6ca62  >mylog
  379  vim mylog 
  380  cd ..
  381  cd testbed/terraform/
  382  vim aws.tf 
  383  terraform destroy
  384  terraform apply
  385  vim aws.tf 
  386  terraform destroy
  387  ls
  388  ll
  389  cd ..
  390  ll
  391  cd terratest/
  392  ls
  393  vim my.tf 
  394  rm *
  395  ll
  396  cp -r ../terraform/* .
  397  ll
  398  vim aws.tf 
  399  rm terraform.*
  400  terraform apply
  401  terraform get 
  402  terraform plan
  403  terraform apply
  404  terraform destroy
  405  vim aws.tf 
  406  terraform plan
  407  terraform apply
  408  terraform destroy
  409  vim aws.tf 
  410  terraform get
  411  terraform plan
  412  terraform apply
  413  vim aws.tf 
  414  terraform get
  415  terraform plan
  416  terraform apply
  417  terraform destroy
  418  vim aws.tf 
  419  terraform get
  420  terraform plan
  421  terraform destroy
  422  terraform apply
  423  vim aws.tf 
  424  terraform destroy
  425  vim aws.tf 
  426  terraform get
  427  vim aws.tf 
  428  terraform get
  429  vim aws.tf 
  430  terraform get
  431  terraform plan
  432  terraform apply
  433  terraform destroy
  434  vim aws.tf 
  435  terraform get
  436  terraform plan
  437  terraform apply
  438  vim aws.tf 
  439  cd terraform/aws/vpc/
  440  ll
  441  vim main.tf 
  442  terraform  destroy
  443  cd ../..
  444  cd ..
  445  ll
  446  terraform destroy
  447  vim aws.tf 
  448  terraform get
  449  terraform plan
  450  terraform apply
  451  terraform destroy
  452  vim aws.tf 
  453  terraform get
  454  terraform plan
  455  terraform apply
  456  ping 35.166.246.244
  457  vim aws.tf 
  458  terraform destroy
  459  vim aws.tf 
  460  vim terraform/aws/route53/dns/main.tf ll
  461  ll
  462  rm terraform.*
  463  vim terraform/aws/route53/dns/main.tf 
  464  fg worker_count
  465  terraform get
  466  terraform plan
  467  terraform apply
  468  ping 35.166.246.244
  469  ping 34.210.104.192
  470  terraform destroy
  471  cd ..
  472  cd terraform/
  473  terraform destroy
  474  cd
  475  cd mantl/
  476  terraform destroy
  477  cd
  478  ls
  479  cd testbed/
  480  ls
  481  cd ansible/
  482  ll
  483  cd ..
  484  tree
  485  :q
  486  mkdir webappdb
  487  cd webappdb/
  488  pip install snappass
  489  sudo pip install snappass
  490  /Volumes/FreeAgentGoFlexDrive/KVMimages/binaries/kube-proxy ; exit;
  491  /Volumes/FreeAgentGoFlexDrive/KVMimages/binaries/canal_cni ; exit;
  492  cd ..
  493  git clone https://github.com/kubernetes/kubernetes.git
  494  cd kubernetes/
  495  ls
  496  make
  497  /Volumes/FreeAgentGoFlexDrive/BBTDocument/BBTMaterial/linux-Lessons/linux_labs/li_lab2/Makefile ; exit;
  498  /Volumes/FreeAgentGoFlexDrive/BBTDocument/BBTMaterial/linux-Lessons/linux_labs/li_lab3/mkdemo/d8-normal/Makefile ; exit;
  499  ./hello.py
  500  exit
  501  ll
  502  vim hello.c
  503  make
  504  vim hello.c
  505  make
  506  vim hello.c
  507  make
  508  vim hello.h 
  509  make
  510  vim hello.c
  511  make
  512  vim hello.h 
  513  vim hello.c
  514  make
  515  vim hello.c
  516  make
  517  vim hello.h 
  518  make
  519  vim makefile 
  520  make
  521  vim make
  522  vim makefile 
  523  make
  524  ll
  525  vim makefile 
  526  make
  527  vim makefile 
  528  make
  529  vim makefile 
  530  make
  531  vim makefile 
  532  ./exec 
  533  vim makefile 
  534  make
  535  rm exec 
  536  make
  537  ll
  538  ./exec 
  539  make
  540  vim makefile 
  541  make
  542  vim makefile 
  543  make
  544  rm exec 
  545  make
  546  vim make
  547  vim makefile 
  548  cd ..
  549  mv cprog/ cmake
  550  ll
  551  cd cmake/
  552  ls
  553  vim makefile 
  554  cd ..
  555  touch makeloop
  556  cd makeloop 
  557  rm makeloop 
  558  mkdir makeloop
  559  cd makeloop/
  560  touch makefile
  561  vim makefile 
  562  make
  563  vim makefile 
  564  make
  565  vim makefile 
  566  make
  567  vim makefile 
  568  cp ../cmake/hello.*
  569  cp ../cmake/hello.* .
  570  ll
  571  vim makefile 
  572  make
  573  vim makefile 
  574  make
  575  vim makefile 
  576  make
  577  vim makefile 
  578  cd ..
  579  ll
  580  cd python/
  581  ls
  582  touch makefile
  583  ./hello.py
  584  sudo -s
  585  python hello.py
  586  vim makefile 
  587  make
  588  ll
  589  vim mytest.py 
  590  vim makefile 
  591  vi test.py 
  592  vim test.py 
  593  vim mytest.py 
  594  vim makefile 
  595  mv mytest.py unittest.py
  596  vim unittest.py 
  597  make
  598  make unittest
  599  vim makefile 
  600  make utest
  601  vim unittest.py
  602  touch test
  603  vim test
  604  docker-machine ls
  605  docker-compose
  606  docker 
  607  docker-machine create --driver virutalbox default
  608  virtualbox
  609  docker-machine create --driver=virtualbox vbox-test
  610  docker-machine ls
  611  docker-machine env vbox-test
  612  ping 192.168.99.100
  613  docker-manager
  614  docker-machine
  615  history
  616  vim note
  617  vim test
  618  cd ..
  619  ll
  620  cd ansible/
  621  ls
  622  vim READ 
  623  cd ..
  624  cd ansiable/
  625  ls
  626  ll
  627  cd ..
  628  ls
  629  ll
  630  cd ansible/
  631  ls
  632  vim makefile 
  633  exit
  634  cd ..
  635  ll
  636  cd ..
  637  mkdir onepagedemo
  638  cd onepagedemo/
  639  git init
  640  touch README.md
  641  git status
  642  git add README.md 
  643  git commit -m "add README.md
  644  "
  645  git remote add origin https://github.com/hqzhang/OnePageDemo
  646  push -u origin master
  647  git push -u origin master
  648  cp ~/testbed/* .
  649  cp ~/testbed/* . -r
  650  cp -r ~/testbed/* . -r
  651  cp -R ~/testbed/*
  652  ll
  653  cp -R ~/testbed/* .
  654  ll
  655  vim .git/config 
  656  ll
  657  cd cpp/
  658  ls
  659  vim hello.cpp 
  660  make
  661  vim hello.cpp 
  662  make
  663  vim hello.cpp 
  664  make
  665  vim hello.cpp 
  666  make
  667  vim hello.cpp 
  668  make
  669  cd
  670  cd testbed/
  671  ls
  672  cd ansible/
  673  ls
  674  vim makefile 
  675  vim mypb.yml 
  676  mv mypb.yml hello.yml
  677  vim makefile 
  678  make
  679  ll
  680  vim READ 
  681  cd ..
  682  cd ansiable/
  683  ls
  684  ll
  685  cd 
  686  ll
  687  cd .ansible
  688  ll
  689  ls cp/
  690  ls /tmp
  691  cd
  692  vim .ansible.cfg 
  693  echo $ANSIBLE_CONFIG
  694  cd testbed/
  695  cd ansible/
  696  ls
  697  vim site.yml 
  698  vim myplaybook.yml 
  699  vim ~/.ansible.cfg 
  700  cd ..
  701  cd mytest/
  702  ls
  703  cd ansible/
  704  ls
  705  cd hosts 
  706  vim hosts 
  707  mkdir -p /etc/ansible/
  708  sudo mkdir -p /etc/ansible/
  709  sudo touch -p /etc/ansible/hosts
  710  sudo touch /etc/ansible/hosts
  711  sudo vim /etc/ansible/hosts 
  712  ip a
  713  ifconfig
  714  sudo vim /etc/ansible/hosts 
  715  ansible weblocal -m ping
  716  vim ~/.ansible.cfg 
  717  ansible weblocal -m ping
  718  ssh hongqizhang@localhost
  719  cd ..
  720  ls .ssh/
  721  ssh-copy-id -i .ssh/id_rsa.pub hongqizhang@localhost
  722  ssh hongqizhang@localhost ls
  723  cd testbed/ansible/
  724  ls
  725  ansible weblocal -m ping
  726  ansible-playbook hello.yml 
  727  vim hello.yml 
  728  vim roles/mytest/
  729  vim roles/mytest/tasks/main.yml 
  730  vim roles/nginx/tasks/main.yml 
  731  vim hello.yml 
  732  ansible-playbook hello.yml 
  733  ll roles/
  734  vim hello.yml 
  735  ansible-playbook hello.yml 
  736  ssh hongqizhang@localhost sudo ls
  737  vim /etc/sudoers
  738  sudo vim /etc/sudoers
  739  ssh hongqizhang@localhost sudo ls
  740  sudo vim /etc/sudoers
  741  ssh hongqizhang@localhost sudo ls
  742  ansible-playbook hello.yml 
  743  vim roles/mytest/tasks/main.yml 
  744  vim roles/nginx/tasks/main.yml 
  745  vim hello.yml 
  746  ansible-playbook hello.yml 
  747  brew install nginx
  748  sudo ngnix
  749  sudo nginx
  750  vim /usr/local/etc/nginx/nginx.conf
  751  sudo nginx
  752  vim /usr/local/etc/nginx/nginx.conf
  753  cd /usr/local/etc/nginx/
  754  ll
  755  vim nginx.conf
  756  find -name index.*
  757  find -name index.html
  758  find --name index.html
  759  find --help
  760  find index.html
  761  cd ..
  762  cd var/
  763  ls
  764  cd www/
  765  ll
  766  mv index.html index.html.bk
  767  service nginx restart
  768  sudo nginx -s stop
  769  sudo nginx
  770  sudo nginx -s stop
  771  sudo nginx
  772  ll
  773  cd ..
  774  cd etc/nginx/
  775  ls
  776  vim nginx.conf
  777  cd
  778  cd testbed/
  779  mkdir bootstrap
  780  cd bootstrap/
  781  touch myrun
  782  vim myrun 
  783  q
  784  cd
  785  cd /usr/local/etc/nginx/ç
  786  cd ..
  787  git clone https://github.com/hqzhang/cloudtestbed.git
  788  ls
  789  cp testbed/* cloudtestbed/
  790  cp testbed/* cloudtestbed/ -r
  791  cp -r testbed/* cloudtestbed/ 
  792  cd cloudtestbed/
  793  ls
  794  git flag
  795  git status
  796  git add *
  797  git status
  798  git commit -a -m "init"
  799  git status
  800  git push
  801  cd ..
  802  cd mytest/
  803  ls
  804  ll
  805  cd ../cloudtestbed/
  806  ls
  807  cd ..
  808  cd testbed/
  809  ls
  810  history
hongqizhang@hongqis-MBP:~/testbed$ cd ..
hongqizhang@hongqis-MBP:~$ cd cloudtestbed/
hongqizhang@hongqis-MBP:~/cloudtestbed$ ls
CppCourses	ansible		cmake		dockfile	java		mytest		shef		webappdb
README.md	bash		cpp		golan		makeloop	puppet		terraform
ansiable	bootstrap	dockcomp	images		my.py		python		terratest
hongqizhang@hongqis-MBP:~/cloudtestbed$ fn How*
find: illegal option -- i
usage: find [-H | -L | -P] [-EXdsx] [-f path] path ... [expression]
       find [-H | -L | -P] [-EXdsx] -f path [path ...] [expression]
hongqizhang@hongqis-MBP:~/cloudtestbed$ cd mytest/
hongqizhang@hongqis-MBP:~/cloudtestbed/mytest$ ls
ansible		jenkinsparse	jenkinsparse.py	myjson		mylog
hongqizhang@hongqis-MBP:~/cloudtestbed/mytest$ cd .
hongqizhang@hongqis-MBP:~/cloudtestbed/mytest$ cd ..
hongqizhang@hongqis-MBP:~/cloudtestbed$ fg apach
hongqizhang@hongqis-MBP:~/cloudtestbed$ cd ..
hongqizhang@hongqis-MBP:~$ ls
Applications			Music				kubernetes			testbed
Desktop				Pictures			mantl				untitled folder
Documents			Public				mytest				workspace
Downloads			VirtualBox VMs			onepagedemo
Library				cloudtestbed			snappass
Movies				docker-machine			snappass-nginx-blog-post
hongqizhang@hongqis-MBP:~$ cd cloudtestbed/
hongqizhang@hongqis-MBP:~/cloudtestbed$ ls
CppCourses	ansible		cmake		dockfile	java		mytest		shef		webappdb
README.md	bash		cpp		golan		makeloop	puppet		terraform
ansiable	bootstrap	dockcomp	images		my.py		python		terratest
hongqizhang@hongqis-MBP:~/cloudtestbed$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	terraform/.aws.tf.swp
	terraform/myterraform/
	terraform/terraform.py

nothing added to commit but untracked files present (use "git add" to track)
hongqizhang@hongqis-MBP:~/cloudtestbed$ ls H*
ls: H*: No such file or directory
hongqizhang@hongqis-MBP:~/cloudtestbed$ ls h*
ls: h*: No such file or directory
hongqizhang@hongqis-MBP:~/cloudtestbed$ ls
CppCourses	ansible		cmake		dockfile	java		mytest		shef		webappdb
README.md	bash		cpp		golan		makeloop	puppet		terraform
ansiable	bootstrap	dockcomp	images		my.py		python		terratest
hongqizhang@hongqis-MBP:~/cloudtestbed$ vim mytestbed
hongqizhang@hongqis-MBP:~/cloudtestbed$ vim mytestbed

Welcome to the cloudtestbed wiki!

This wiki will demo cloud related coding and tools shown as followings:

== Quick Links ==
###Cloud Programming###
1)  KVM vs VirtualBox
2)  Kubernetes vs Networking
3) VMWare vs EXSi
5) Docker Container
6) Openstack Usage
7) AWS Usage
* [Gemu vs KVM](https://github.com/hqzhang/cloudtestbed/wiki/Gemu-vs-KVM)
* [Configure VM using Ansible](https://github.com/hqzhang/cloudtestbed/wiki/Configure-VM-using-Ansible)
* [Launch VM using Terraform](https://github.com/hqzhang/cloudtestbed/wiki/Launch-a-VM-using-Terraform)
* [Launch CoreOS on EXSi](https://github.com/hqzhang/cloudtestbed/wiki/Launch-Coreos-on-ESXi)
* [Launch CoreOS on VirtualBox](https://github.com/hqzhang/cloudtestbed/wiki/Launch-CoreOS-on-VirtualBox)
###Web Programming
1) App web vs xx web
2) REST API client and Server
3) Tomcat vs Apach server
4) Eclips Usage
* [Json Editor and Json Schema](https://github.com/hqzhang/cloudtestbed/wiki/Json-Editor-and-Json-Schema
* [Setup a File Server](https://github.com/hqzhang/cloudtestbed/wiki/Setup-a-File-Server)
###1. Database Access
1) SQL vs NonSQL
* [Setup ETCD Cluster](https://github.com/hqzhang/cloudtestbed/wiki/Setup-ETCD-Cluster)
3) MongDB usage
4) MySQL usage
####3. Android Programming
* [Android Coding](https://github.com/hqzhang/cloudtestbed/wiki/Android-Coding)
1) Android SDK vs NDK
2) Android JNI
3) library create and application
4) Async Task vs Services
####5. Devops
* [Git Commands](https://github.com/hqzhang/cloudtestbed/wiki/Git-Commands)
* [Jenkins Usage](https://github.com/hqzhang/cloudtestbed/wiki/Jenkins-Usage
* [Github Pull Request](https://github.com/hqzhang/cloudtestbed/wiki/Github-Pull-Request)
* [Setup Jenkins](https://github.com/hqzhang/cloudtestbed/wiki/Setup-Jenkins)
2) TCP/IP and Applications
3) Git vs Github Usage
4) Linux Commands Usage
######Programming
* [Setup Development Environment](https://github.com/hqzhang/cloudtestbed/wiki/Setup-Development-Environment)
* [Python Coding](https://github.com/hqzhang/cloudtestbed/wiki/Python-Coding)
* [Golang Coding](https://github.com/hqzhang/cloudtestbed/wiki/Golang-Coding)
* [C Coding](https://github.com/hqzhang/cloudtestbed/wiki/C-Coding)
* [C Coding](https://github.com/hqzhang/cloudtestbed/wiki/C-Coding)
* [Java Coding](https://github.com/hqzhang/cloudtestbed/wiki/Java-Coding)
* [C++ Coding](https://github.com/hqzhang/cloudtestbed/wiki/C++-Coding)
* [Makefile](https://github.com/hqzhang/cloudtestbed/wiki/Makefile)

