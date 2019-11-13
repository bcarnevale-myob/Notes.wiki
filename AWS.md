## VPC

- Virtual Private Cloud
- Virtual network dedicated to your AWS account
  - You have full control over who has access to the AWC resources in your VPC
  - When you create an account you get a VPC by default
- **Subnet**: range of IP addresses in your VPC
- **Route table**: set of rules (routes) that determines where network traffic is directed
- **Internet gateway**: allows communication between instances in your VPC
- **VPC endpoint**: allows you to privately connect to your VPC

## Security Groups (SG)

- Virtual firewall that controls traffic for one or more instances
- Default security groups are applied to instances if one is not specified
- Specify rules that allow traffic to and from associated instances

## NACL

- Network access control list
- Optional layer of security for the VPC
- Controls traffic in and out of one or more subnets
- _Rule Number_: Rules are evaluated starting at the lowest number. As soon as a rule matches traffic, it is applied
- _Type_: type of traffic
- _Protocol_: can specify any protocol that has a standard protocol number
- _Port range_: listening port or port range for the traffic
- _Source_: source of traffic (inbound rules only)
- _Destination_: destination of traffic (outbound rules only)
- _Allow/Deny_: whether to allow or deny traffic
- **Default**: configured to allow all traffic to flow in and out of subnets

## Routing Table

- Set of rules (routes) that determines where network traffic is directed
- _Main Route Table_: the route table that automatically comes with your VPC. Controls routing for all your subnets that are not explicitly associated with any other route table 
- _Custom Route Table_: route table your create for your VPC
- _Route table association_: association between route table and subnet
- _Destination_: destination CIDR where you want your traffic from the subnet to go
- _Target_: the target in which to send the destination traffic (e.g. internet gateway)
- _Local Route_: default route for communication within the VPC

## Gateway

- A service for creating, publishing, maintaining, monitoring, and securing REST and WebSocket APIs at any scale
- Internet gateway: allows instances in the VPC to communicate with each other and the internet
  - To use, subnets route table should contain a route that directs internet bound traffic to the internet gateway
 
## Subnets

- _Public_: associated with a route table that has a route to internet gateway
- 

## DNS

- Amazon Route 53 (DNS service)
- Highly scaleable and reliable
- Three main functions
  1. Register domain names
  2. Route internet traffic to the resources in your domain
  3. Send health checks

## BGP

- Border gateway protocol
- A way to make routing decisions
- _Autonomous System_: network controlled by a single entity (typically an ISP)
- **Peering**: two routers that have established a TCP connection for exchanging BGP information
- Once a BGP session is established, routers advertise a list of network routes that they have access to which assists with finding the shortest path

## CDN

- Content Delivery Network (Amazon CloudFront)
- A geographically distributed group of servers which work together to provide fast delivery of internet content
- Most web traffic is served through a CDN
- Benefits
  - Improving load times 

### Checkback

1. Can all IP addresses in the range be used

- There are reserved IP addresses
  - network address of all 0's = this network, sending broadcast messages to the network
  - network address all 1's = all networks, sending broadcast messages to all networks
  - entire all 0's = any network
  - entire all 1's = all hosts in network

2. How many AZ's in each region\

- 66 AZ's in 21 regions

3. Does SG just control outgoing

- inbound and outbound traffic

4. What do you specify in SG

- the inbound and outbound traffic you want to allow

5. What do you specify in NACL

- the inbound and outbound traffic you want to allow

6. NACL v SG

- NACL on subnet
- SG on instance
- NACL is stateless, changes applied to incoming will not be automatically applied to outgoing
- SG is stateful, changes applied to incoming will automatically be applied to outgoing
- NACL support allow and deny rules
- SG everything is set to deny but can apply allow rules
- NACL apply rules by number order
- SG apply all rules
- SG is first layer of defence, NACL is second

7. NAT stands for

- network address translation

8. How does a route table know where to send the packet

- 

9. What is Route 53 hosted zone called in DNS standards

- A collection of records managed together