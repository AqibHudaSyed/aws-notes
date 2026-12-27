# Exam topics: EC2

Notes: [EC2](../README.md)

## EC2 fundamentals

- User data runs once, at the first boot, as root.
- Public IP changes after stop and start. Private IP stays the same.
- Instance families: C for CPU, R for RAM, I for local disk I/O, M and T for balanced work.
- Security groups have only allow rules and are stateful. Inbound is blocked and outbound is allowed by default.
- Timeout means a security group problem. Connection refused means the app is not running.
- Ports: 22 SSH and SFTP, 21 FTP, 80 HTTP, 443 HTTPS, 3389 RDP, 3306 MySQL, 5432 PostgreSQL.
- On-Demand for short unknown work, Reserved or Savings Plan for steady work, Spot for work that can stop.
- Dedicated Host for per socket or per core licenses. Capacity Reservation gives capacity in one AZ but no discount.
- Spot gives a 2 minute notice. To stop it for good, cancel the request first and then terminate the instances.

## Networking, placement and hibernate

- Elastic IP is a fixed public IPv4. A DNS name or load balancer is a better design.
- Cluster placement: one AZ, lowest latency. Spread: max 7 instances per AZ. Partition: Kafka, Cassandra, Hadoop.
- An ENI is tied to one AZ. Move it to keep the same private IP during failover.
- Hibernate saves RAM to the root volume. The root volume must be EBS, encrypted and large enough.

## Keyword to answer

| If the question says | Think |
|---|---|
| Cheapest, can be interrupted, batch | **Spot** |
| Database running all the time for 3 years | **Reserved** or **Savings Plan** |
| Steady use but instance family may change | **Convertible RI** or Compute Savings Plan |
| Existing per socket or per core license | **Dedicated Host** |
| Must have capacity in one AZ, short event | **Capacity Reservation** |
| Lowest latency between instances | **Cluster** placement group |
| Kafka, Cassandra, Hadoop | **Partition** placement group |
| Max 7 critical instances per AZ | **Spread** placement group |
| Site is timing out | **Security group** |
| Fixed private IP for failover | **ENI** |
| Run script at first launch | **User data** |

## Quick check

1. A nightly image processing job can restart if it stops. Cheapest option?
2. You terminated Spot Instances but new ones keep starting. Why?
3. The browser says connection refused on port 80. Is it the security group?
4. A company has Windows licenses counted per physical core. Which option?
5. Which placement group suits a 100 node Cassandra cluster?
6. What are the three main conditions on the root volume for Hibernate?

<details>
<summary>Answers</summary>

1. Spot.
2. The Spot request is persistent and still active. Cancel the request first.
3. Probably not. Traffic reached the instance, but the web server is not running.
4. Dedicated Host.
5. Partition.
6. It must be EBS, encrypted, and big enough to hold the RAM.
</details>
