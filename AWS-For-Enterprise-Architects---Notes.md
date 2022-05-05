Course videos:
    https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c02/learn/lecture/13528316

Course materials:
    [TODO Update] https://courses.datacumulus.com/downloads/certified-solutions-architect-pn9/

Course slides:
    [TODO Update] https://media.datacumulus.com/aws-saa/AWS%20Certified%20Solutions%20Architect%20Slides%20v3.6.pdf

    or tneal/dev/books

[TODO Add course notes to S3 bucket]



===========================================

# EC2
### SSHing to EC2
For amazon-linux2 EC2 instances, the username for connecting is ec2-user.
A typical connect command is
```
ssh -i keys/webserver-keypair.pem ec2-user@3.25.226.198
```

## Security Groups
Security groups are firewalls on EC2 instances

It's good practice to have a separate security group for SSH access

## Installing apache onto EC2
Installing apache onto EC2 amazon linux 2:
```
yum install -y httpd.x86_64
systemctl start httpd.service
systemctl status httpd.service
systemctl enable httpd.service # will restart after reboot now
```

And update the apache homepage:
```
echo "Hello World from $(hostname -f)" > /var/www/html/index.html
```
and load up http://13.211.95.200/ (public IP of the instance)

## Bootstrapping
The process of adding commands to a machine when it boots up.


You add system commands in the 'user data' section os the EC2 instance details.
My example was
```
#!/bin/bash
# Use this for your user data (script without newlines)
# install httpd (Linux 2 version)
yum update -y
yum install -y httpd.x86_64
systemctl start httpd.service
systemctl enable httpd.service
```

## EC2 instance types

### On-demand
Billed per second, the most expensive

### Reserved instance
Pay for a year upfront, up tp 75% cheaper than on-demand.
Ideal for predictably long-running workload like a DB.
Convertible reserved instance - you can change the EC2 instance type
Scheduled reserved instance - you only need for scheduled workloads

### Spot instances
Up to 90% discount
They can be lost at any time
Useful for workloads that are resilient to failure: retryable batch jobs, data analysis, image processing etc.
Don't use for critical jobs or databases.

### Dedicated host
Reserved for 3 years in advance
You can see sockets and cores  so ideal for core-licensed software (BYOL Bring Your Own License model)
Full control over instance placement.
### Dedicated instances
Running on hardware dedicated to you.
May share hardware with other instances in the same account.
No control over instance placement.

## Pricing examples
m4.large
On-demand       10c / hour
Spot            3c - 4.5c / hour
Reserved 1yr    6 c / hour
Reserved 3yr    4.3c / hour

Price for 1 year on-demand: $876
Price for 1 year reserved:  $525

## Spot instances
Set a max price or request a spot 'block'.
If you want  to cancel a spot request, cancel the spot request first then terminate any running instances.
If you terminate instances without cancelling, they will; re-spawn :-)

## Spot fleet
Allows us to automatically choose spot instances with the lowest price.
A set of spot instances with multiple launch pools.
Strategies to allocate spot instances:
* Lowest price - chooses pool with lowest price. Great for short workload
*  Diversified - spread across all pools. Great for higher availability & long workloads.
* capcacity optimised - pool with optimum capacity for the number of instances.


## Instance types
* R: lots of RAM
* C: lots of CPU
* M: medium or middle, web app ideal
* I: good I/O e.g. disk
* G: GPU, video rendering of machine learning
* T2/T3: burstable instances.
* T2/T3: unlimited

Much more at www.ec2instances.info

T2/T3 burstable - generate burst credits over time. When bursting, CPU is GREAT. RUn out, it is BAD.

## AMIs
AMIs are tied to a region!!!!
Advantages
- Preinstalled packages
- Faster boot times (no need for ec2 user data)
- Install app ahead of time (for faster boot and auto-scaling)
- Preinstalled software
- Preinstalled security stuff

AMIs live in S3
They are private and locked for your account & region
Inexpensive to store AMIs (due to S3 being inexpensive) but do remember to delete your unused ones


### Copying AMIs
You can't copy an encrypted AMI without the secret
To copy a Windows AMI or an AWS AMI which has a billingProduct code attached to it, you start an instance of that type and then create a new AMI from it.

##Placement groups
Algorithms for deciding how your instances are distributed
- Cluster. Same rack, same Availability Zone -> low latency, high failure risk.
    Ideal for big data job that needs to complete fast; appl that needs high network IO.
- Spread. Spread across many AZs. Max 7 instances per AZ -> high latency, low risk of  failure.
    Ideal for applications whwere instance failures must be isolated from each other.
- Partitioned. Spread across multiple racks & AZs but 100s instances per cluster.
    Ideal for distributed big data apps: Hadoop, Cassandra, Kafka.

## Elastic network interface
A logical equivalent to a network card.
Bound to a specific AZ.
An ENI has:
- One or  more private IPv4
- One elastic IP per private IP
- One public IP
- One or more security groups
- A MAC address

Can be attached to an EC@ instance
Can have a security groip attached to them

##EC2 hibernate
When an instance is STOPPED, the storage is retained
When an instance is TERMINATED the storage is discarded.
When an instance is HIBERNATED, the in-memory state (RAM) is preserved by writing to attached root volume. The OS is not stopped. Boots are MUCH quicker.
Requires an encrypted EBS volume which is large enough to fit the RAM on it.
Only available for on-demand and reserved instances.
Why use hibernate?
- Preserve state of long-running processes
- For slow-start up apps, e.g. when a cache needs to be warmed up

## General EC2 notes
EC2 instances are billed by the second. t2.micro is free.
SSH is on prt 22. Lock down the security group to your IP.
Timeouts are usually security group issues.
Permission issues -> chmod 0400 key.perm
Security groups can reference other security groups (instead of IPs)
4 EC2 launch modes:
- On demand
- Reserved
- Spot pricing
- Dedicated host

Basic instance categories:
R(am)
C(pu)
M(edium)
I(o)
G(pu)
T(burstable)

AMIs are preinstalled images which give you a faster boot time
AMIs can be copied across regions and accounts. You can only see an AMI in the region in which it was created. You can copy it to another region though, when it turns into a new AMI in that region.
AMI id is region-locked. When you create a copy in another region, it has a new ID.

EC2 instances can be started in placement groups:
- Cluster
- Spread

# High Availability And Scalability

## Why use a load balancer?

- Spread load across instances
- Expose a single entrypoint (DNS) to your application
- Handle health checks and downstream failures
- SSL termination
- Stickiness with cookies
- HA across AZs
- Separate public from private traffic

##Types of ELB
- Classic V1 Old generation (from 2009 :-) ): http; https; tcp
- Application LB (V2 new generation, from 2016): http; https; websocket
- Network LB (v2 - new generation, from 2017): http; TLS (secure TCP); UDP

ELBs can be setup as internal (private IPs) or external (public IPs)

## Good to know
LBs can scale but not  instantaneously
Troubleshooting
- 4XX are client-induced errors (not found, bad request etc.)
- 5XX are application errors (internal error etc.)
- 503 means the LB is at capacity or has no registered target
Monitoring
- ELB access logs will log all requests
- Cloudwatch metrics will give you aggregate stats (connections etc.)

## CLB
Classic LB is level 4(tcp) and level 7 (http)

## ALB
Application LB is layer 7 (http)
ALB is a great fit for micro-services and container based applications
Each ALB has a fixed hostname
App servers do not see client IP directly (it is available in header X-forwarded-for)
Also available is X-forwarded-port and X-forwarded-proto
ALB provides load balancing to multiple http applications across machines

Features:
- Load balancing to multiple apps on the same machine  (e.g. via  containers)
- http/2 and websockets
- Redirects (e.g. http -> https)
- Routing tables to different groups
-- Path based routing (example.com/a and example.com/b)
-- Hostname based routing (a.example.com and b.example.com)
-- Query string and header based routing (example.com/show?a=1)
- Port mapping to map to a dynamic port in ECS

## ALB Target Groups
Can be...
- EC2 instances (can be managed by an auto-scaloing group)
- EC2 tasks
- Lambda functions
- IP addresses (must be private IPs)

## Network LB
Layer 4 (TCP & UDP)
NLB Have fixed IP, can be auto-assigned by AWS or pre-allocated (Elastic IP)
- That is one fixed IP per Availability Zone
NLB traffic is forwarded as if the NLB isn't there, so webservers behind it need to have a SG which allows traffic through from 0.0.0.0
