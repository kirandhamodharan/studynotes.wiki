When you create an Amazon VPC, you must specify the IPv4 address.  
* Private IP address ranges :-
  1. 10.0.0.0–10.255.255.255 (10.0.0.0/8)
  2. 172.16.0.0–172.31.255.255 (172.16.0.0/12)
  3. 192.168.0.0–192.168.255.255 (192.168.0.0/16)

* **Secondary CIDR Blocks** can also be added after VPC is created. It should be from the same group but not overlapping.
* Smallest CIDR block - "../28"
* Biggest CIDR block - "../16"

VPC components:
* Subnets
* Route tables
* Dynamic Host Configuration Protocol (DHCP) option sets - DHCP is the process that assigns an IP address on a network
  * Only one "DHCP Options" can be assigned to a VPC
* Security groups
* Network Access Control Lists (ACLs)  
Below are ***Optional** components*
* Internet Gateways (IGWs)
* Elastic IP (EIP) addresses
* Elastic Network Interfaces (ENIs)
* Endpoints
* Peering
* Network Address Translation (NATs) instances and NAT gateways
* Virtual Private Gateway (VPG), Customer Gateways (CGWs), and Virtual Private
Networks (VPNs)  

---
## Subnets
* AWS reserves the first four IP addresses and the last IP address
    * 0: Network address
    * 1: VPC router
    * 2: Reserved by AWS. The IP address of the DNS server is the base of the VPC network range plus two. For VPCs with multiple CIDR blocks, the IP address of the DNS server is located in the primary CIDR. We also reserve the base of each subnet range plus two for all CIDR blocks in the VPC. For more information, see Amazon DNS Server.
    * 3: Reserved by AWS for future use.
    * last IP address: Network broadcast address. AWS does not support broadcast in a VPC, therefore this address is reserved.
* Subnets reside within one Availability Zone and cannot span zones
* Types
    * Public - IGW
    * Private, or 
    * VPN-only
* Default Amazon VPC 
    * One public subnet in every Availability Zone within the region, with a netmask of /20.
* Once an (EC2) instance is created in an subnet it cannot be moved to another one.

## Route Tables
* Each subnet must be associated with a route table, which controls the routing for the
subnet. If you don’t explicitly associate a subnet with a particular route table, the subnet
uses the main route table.

## Internet Gateways
* An IGW provides a target in your Amazon VPC route tables for Internet-routable
traffic
* IGW translates addresses 
    * When traffic is sent from the instance to the Internet, the IGW translates the reply address to the instance’s public IP address
    * When an instance receives traffic from the Internet, the IGW translates the destination address (public IP address) to the instance’s private IP address and forwards the traffic

## Elastic IP Addresses
* EIPs are specific to a region
* EIPs remain associated with your AWS account until you explicitly release them
* There are charges for EIPs allocated to your account, even when they are not associated with a resource

## Elastic Network Interfaces (ENIs)
* They can have one public IP address and multiple
private IP addresses.
* If there are multiple private IP addresses, one of them is primary.
* Assigning a second network interface to an instance via an ENI allows it to be dual-home (have network presence in different subnets).

## Endpoints
* Enables you to create a private connection between your Amazon
VPC and another AWS service without requiring access over the Internet or through a NAT
instance, VPN connection, or AWS Direct Connect. You can create multiple endpoints for a
single service, and you can use different route tables to enforce different access policies from
different subnets to the same service.

## Peering
* An Amazon VPC peering connection is a networking connection between two Amazon VPCs
that enables instances in either Amazon VPC to communicate with each other as if they are
within the same network
* Peering connections are created through a request/accept protocol
* peering is a one-to-one
relationship between Amazon VPCs (No transitive)
* You cannot create a peering connection between Amazon VPCs that have matching or
overlapping CIDR blocks.
* Inter-Region VPC Peering is not supported

## Security Groups
* Virtual firewall
* **stateful**
* ***Default security group*** allows communication between all resources within the security group, allows all outbound traffic, and denies all other traffic.
* You can create up to 500 security groups for each Amazon VPC.
* up to 50 inbound and 50 outbound rules to each security group
* Instances associated with the same security group can’t talk to each other unless you add
rules allowing it (with the exception being the default security group)

## Network Access Control Lists (ACLs)
* firewall on a subnet level.(Security Group was at instance level)
* **stateless**
* When you create a custom network ACL, its initial configuration will deny all inbound
and outbound traffic until you create rules that allow otherwise.
* Supports allow rules and deny rules

## Network Address Translation (NAT) Instances and NAT Gateways
AWS provides NAT instances and NAT gateways to allow instances deployed in private subnets to gain Internet access.
* NAT gateway provides better availability and higher bandwidth, and requires less administrative effort than NAT instances
* NAT Instance - An Amazon Linux Amazon Machine Image (AMI) that is designed to accept traffic from instances within a private subnet, translate the source IP address to the public IP address of the NAT instance, and forward the traffic to the
IGW.
* NAT Gateway - an Amazon managed resource that is designed to operate just like a NAT
instance, but it is simpler to manage and highly available within an Availability Zone.

## Virtual Private Gateways (VPGs), Customer Gateways (CGWs), and Virtual Private Networks (VPNs)
* Amazon VPC offers two ways to connect a corporate network to a VPC: 
    * VPG and 
    * CGW
* VPG - A virtual private gateway (VPG) is the virtual private network (VPN) concentrator on the AWS side of the VPN connection between the two networks.
* CGW - A customer gateway (CGW) represents a physical device or a software application on the customer’s side of the VPN connection.
* VPN - After these two elements of an Amazon VPC have been created, the last step is to create a VPN tunnel. The VPN tunnel is established after traffic is generated from the customer’s side of the VPN connection
* VPGs support both dynamic routing with BGP(Border Gateway Protocol) and static routing
* The VPN connection consists of two tunnels for higher availability to the VPC.