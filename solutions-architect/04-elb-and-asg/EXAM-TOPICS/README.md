# Exam topics: ELB and ASG

Notes: [ELB and ASG](../README.md)

## Load balancers

- Vertical scaling is a bigger machine. Horizontal scaling is more machines. High availability is 2 or more AZs.
- ALB is layer 7: routing by path, host, query string and header. Targets can be EC2, ECS, Lambda and private IPs.
- NLB is layer 4: TCP, UDP and TLS, one static IP per AZ, very high performance.
- GWLB is layer 3: sends traffic through third party firewalls. GENEVE, port 6081.
- EC2 should allow traffic only from the security group of the load balancer.
- The real client IP behind an ALB is in `X-Forwarded-For`.
- Cross-zone load balancing is on by default for ALB, and off for NLB and GWLB.
- SNI allows many certificates on one ALB or NLB. CLB does not support it.
- Deregistration delay is 300 seconds by default.

## Auto Scaling

- An ASG uses only EC2 health checks by default. Turn on ELB health checks to replace instances with a failed app.
- Target tracking keeps a metric near a value. Step scaling changes by alarm size. Scheduled is for known times. Predictive is for repeating patterns.
- Default cooldown is 300 seconds and is mainly for simple scaling.
- A ready AMI makes new instances useful faster.
- The ASG is free. You pay for the resources it creates.

## Keyword to answer

| If the question says | Think |
|---|---|
| Route by URL path or host name | **ALB** |
| Microservices, containers, one load balancer | **ALB** |
| UDP, millions of requests, lowest latency | **NLB** |
| Static or Elastic IP on the load balancer | **NLB** |
| Static IP **and** path routing | **NLB in front of ALB** |
| Third party firewall for all traffic, GENEVE 6081 | **GWLB** |
| Many domains with HTTPS on one load balancer | **SNI** on ALB or NLB |
| Find the real client IP behind an ALB | `X-Forwarded-For` |
| Users get logged out randomly | **Sticky sessions**, or keep sessions in ElastiCache |
| App crashed, but ASG does not replace the instance | Turn on **ELB health check** in the ASG |
| Requests cut when instances are removed | Increase **deregistration delay** |
| Load rises every Monday at 9 AM | **Scheduled scaling** |
| Keep CPU around 50% | **Target tracking** |
| Survive an AZ failure | **Multi-AZ** ASG and ELB |

## Quick check

1. A game server uses UDP and needs very low latency. Which load balancer?
2. The web server log shows only private IPs. How do you get the user IP?
3. You need 3 HTTPS sites with different certificates on one load balancer. What makes it possible?
4. Apache stopped on an instance, but the ASG did nothing. Why?
5. An NLB has 2 targets in AZ 1 and 8 in AZ 2. Default settings. Is the load even?
6. Which scaling policy is best for a sale that starts at 12 AM on Friday?

<details>
<summary>Answers</summary>

1. NLB.
2. Read the `X-Forwarded-For` header.
3. SNI, with an ALB or NLB.
4. The ASG is using only EC2 health checks. Turn on ELB health checks.
5. No. Cross-zone load balancing is off by default on an NLB.
6. Scheduled scaling.
</details>
