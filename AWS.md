## VPC

- Virtual Private Cloud
- Virtual network dedicated to your AWS account
  - You have full control over who has access to the AWC resources in your VPC
  - When you create an account you get a VPC by default
- **Subnet**: range of IP addresses in your VPC
- **Route table**: set of rules (routes) that determines where network traffic is directed
- **Internet gateway**: allows communication between instances in your VPC
- **VPC endpoint**: allows you to privately connect to your VPC

## DNS

- Amazon Route 53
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