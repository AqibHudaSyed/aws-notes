# EC2

Command outputs are samples. Account IDs, resource IDs and IPs are examples, so yours will be different.

## At a glance

- **EC2** = virtual servers that you rent. You choose OS, CPU, RAM, storage, network and firewall.
- **User data** = a script that runs once, at the first boot, as root.
- **Security group** = firewall around the instance. It has only allow rules and it is stateful.
- **Timeout** = usually a security group problem. **Connection refused** = the app is not running.
- Give AWS access to EC2 only with an **IAM role**.
- Buying options: On-Demand, Reserved, Savings Plans, Spot, Dedicated, Capacity Reservations. This is a big exam topic.
- Public IP changes after stop and start. Private IP stays the same.

---

## 1. Budget and billing

- By default even an admin IAM user cannot see billing. Root must first turn on **IAM user and role access to billing information** in the Account page.
- **Budgets** send an email when cost crosses a limit. Make a zero spend budget and a monthly budget.
- **Bills > Charges by service** shows exactly which service cost money.

> **Free tier note:** accounts made **on or after 15 July 2025** use credits. Free tier eligible types for them are `t3.micro`, `t3.small`, `t4g.micro`, `t4g.small`, `c7i-flex.large` and `m7i-flex.large`. Use **`t3.micro`** in labs, and look for the "Free tier eligible" label.

---

## 2. EC2 basics and user data

EC2 = Elastic Compute Cloud. It is Infrastructure as a Service (IaaS).

What you choose at launch:

| Choice | Example |
|---|---|
| AMI (OS image) | Amazon Linux 2023, Ubuntu, Windows, macOS |
| Instance type (CPU, RAM) | `t3.micro` |
| Key pair | For SSH login (`.pem`, or `.ppk` for old PuTTY) |
| Network | VPC, subnet, public IP |
| Firewall | Security group |
| Storage | EBS (network disk) or instance store (local disk) |
| IAM role | Access to other AWS services |
| User data | First boot script |

**User data** installs updates and software automatically. It runs with root rights, so `sudo` is not needed. More work in the script means a slower boot.

> **Note:** many tutorials still use Amazon Linux 2. Its support ended on 30 June 2026. Use **Amazon Linux 2023**. It uses `dnf` in place of `yum`.

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl enable --now httpd
echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
```

**Instance states**

| Action | What happens | Do you pay? |
|---|---|---|
| **Stop** | OS shuts down, EBS data stays | No compute charge, but EBS and Elastic IP are still charged |
| **Start** | Boots again, **public IP changes**, private IP stays | Yes |
| **Reboot** | Restart only, IP does not change | Yes |
| **Hibernate** | RAM saved to disk | No compute charge, EBS is charged |
| **Terminate** | Instance deleted, root EBS deleted by default | No |

Website not opening after launch? Check that the URL starts with `http://` and not `https://`, wait 2 minutes for user data, then check port 80 in the security group.

---

## 3. Instance types

Name format: **`m5.2xlarge`** = `m` family, `5` generation, `2xlarge` size.

| Family | Letters | Good for | Exam hint |
|---|---|---|---|
| **General purpose** | T, M | Web servers, code repos | Balanced |
| **Compute optimized** | C | Batch jobs, media transcoding, HPC, gaming servers, ML | High CPU |
| **Memory optimized** | R, X, Z | In-memory databases, caches, real time big data | High RAM |
| **Storage optimized** | I, D, H | OLTP databases, data warehouse, distributed file systems | High local disk I/O |
| **Accelerated computing** | P, G | GPU work | GPU |

Easy way to remember: **C** = CPU, **R** = RAM, **I** = I/O, **M** = mixed, balanced.

You do not need to remember sizes. You only need to match the workload to the family.

---

## 4. Security groups and ports

A security group controls traffic going in and out of an instance.

**Rules to remember**

- Only **allow** rules. There is no deny rule.
- Default: all **inbound is blocked**, all **outbound is allowed**.
- it is **stateful**. If a request is allowed in, the reply is automatically allowed out.
- One security group can be used on many instances, and one instance can have many security groups. The rules add up.
- It is tied to one **Region and VPC**.
- It works outside the instance. Blocked traffic never reaches the OS.
- The source can be an IP range or **another security group**.

**Timeout or refused?**

| Error | Meaning | What to check |
|---|---|---|
| **Timeout** (keeps loading) | Traffic did not reach the instance | Security group first, then your own firewall, then NACL and routes |
| **Connection refused** | Traffic reached, but nothing is listening | Is the app or service running? |

**Security group as source**

```text
web-sg  attached to web servers
db-sg   attached to database
        inbound: port 3306, source = web-sg
```

Any instance with `web-sg` can reach the database, whatever its IP is. This is better than IP rules, because IPs change when servers are replaced.

See also: [04-elb-and-asg](../04-elb-and-asg/README.md)

**Ports to remember**

| Port | Protocol | Use |
|---|---|---|
| 21 | FTP | File upload, not secure |
| 22 | SSH and SFTP | Linux login, secure file transfer |
| 80 | HTTP | Website, not encrypted |
| 443 | HTTPS | Website, encrypted |
| 3389 | RDP | Windows login |
| 3306 | MySQL, Aurora MySQL | Database |
| 5432 | PostgreSQL | Database |

---

## 5. Connecting to an instance

| Way | Needs port 22? | Needs key pair? | Note |
|---|---|---|---|
| **SSH** | Yes | Yes | Mac, Linux, Windows 10 and later |
| **PuTTY** | Yes | Yes (`.ppk`) | Old Windows |
| **EC2 Instance Connect** | Yes | No, a temporary key is used | In the browser |
| **Session Manager** | **No** | No | Needs IAM role and SSM Agent. Safest option |

```console
$ chmod 0400 EC2Tutorial.pem
$ ssh -i EC2Tutorial.pem ec2-user@13.233.10.20
[ec2-user@ip-172-31-5-10 ~]$ whoami
ec2-user
```

**SSH troubleshooting**

| Message | Reason | Fix |
|---|---|---|
| `Connection timed out` | Security group or firewall | Allow port 22 from your IP |
| `Connection refused` | SSH service not running | Restart the instance |
| `Permission denied (publickey)` | Wrong key or wrong username | Use the right `.pem` and `ec2-user` |
| `UNPROTECTED PRIVATE KEY FILE` | Key file is open to others | `chmod 0400` |
| It worked yesterday, not today | Public IP changed after stop and start | Use the new IP |

---

## 6. IAM role for EC2

See also: [01-iam-and-cli](../01-iam-and-cli/README.md)

Never run `aws configure` with your own keys on an EC2 instance. Anyone who can log in to that server can read them.

Attach a role: **Instance > Actions > Security > Modify IAM role**.

```console
Without a role:
$ aws iam list-users
Unable to locate credentials. You can configure credentials by running "aws configure".

With a role that has IAMReadOnlyAccess:
$ aws iam list-users
{
    "Users": [
        {
            "Path": "/",
            "UserName": "aqib_dec",
            "UserId": "AIDACKCEVSQ6C2EXAMPLE",
            "Arn": "arn:aws:iam::111122223333:user/aqib_dec",
            "CreateDate": "2026-12-25T06:10:00+00:00"
        }
    ]
}
```

IAM changes can take a short time to apply. If you still see AccessDenied after fixing a policy, wait a little and try again.

---

## 7. Buying options

| Option | Discount (up to) | Commitment | Best for |
|---|---|---|---|
| **On-Demand** | None | None | Short work that cannot be interrupted, unknown usage |
| **Reserved (Standard)** | 72% | 1 or 3 years | Steady use, like a database |
| **Reserved (Convertible)** | 66% | 1 or 3 years | Steady use, but instance type may change |
| **EC2 Instance Savings Plan** | 72% | 1 or 3 years, $ per hour | Steady use in one family and Region, flexible size, OS and tenancy |
| **Spot** | 90% | None | Work that can be interrupted |
| **Dedicated Host** | Reservation gives discount | On-Demand, 1 or 3 years | Your own physical server, **bring your own license**, compliance |
| **Dedicated Instance** | None | None | Hardware not shared with other customers |
| **Capacity Reservation** | None | None, cancel anytime | Guaranteed capacity in one **AZ** |

**Details worth remembering**

- On-Demand Linux and Windows are billed per second, after the first minute.
- Reserved payment: All upfront gives the most discount, then Partial, then No upfront.
- Reserved scope can be a Region or one AZ. Only the AZ scope also reserves capacity.
- Unused Standard Reserved Instances can be sold in the Reserved Instance Marketplace.
- Savings Plan: usage above your commitment is charged at On-Demand price.
- a **Compute Savings Plan** (up to 66%) is more flexible. It works across families, Regions, Fargate and Lambda.
- Capacity Reservation is charged **even if you do not run the instance**. For a discount, combine it with a Regional Reserved Instance or a Savings Plan.

**Dedicated Host or Dedicated Instance?**

| | Dedicated Host | Dedicated Instance |
|---|---|---|
| You get | The full physical server | Hardware used only by your account |
| Control where instances sit | Yes | No |
| Per socket or per core license | **Yes** | No |

---

## 8. Spot Instances and Spot Fleet

- Cheapest option, but AWS can take the instance back with a **2 minute notice**.
- Good for: batch jobs, data analysis, image processing, CI/CD, stateless workers.
- **Exam tip:** never use Spot for databases or critical jobs.
- On interruption, the instance can be terminated, stopped or hibernated.

**Request types**

| Type | After interruption |
|---|---|
| One-time | Request is finished, nothing comes back |
| Persistent | Request opens again and starts a new instance |

**Exam tip: how to stop Spot for good.** Cancelling a request does **not** terminate running instances. The right order is:

1. Cancel the Spot **request**.
2. Terminate the **instances**.

In the wrong order, a persistent request will start new instances again.

**Spot Fleet** = a set of Spot and optional On-Demand Instances, picked from many pools (instance type + AZ).

| Strategy | Picks | Use |
|---|---|---|
| `lowestPrice` | Cheapest pool | Short jobs, but highest risk of interruption |
| `diversified` | Spreads over all pools | Long jobs, availability |
| `capacityOptimized` | Pool with most free capacity | Fewer interruptions |
| `priceCapacityOptimized` | Most capacity first, then lowest price | **Best for most cases** |

> **What changed in Spot:**
> - Older material explains Spot as bidding with a max price. Now the Spot price moves slowly with long term supply and demand, and the main reason for interruption is that EC2 needs the capacity back. Exam questions may still talk about a max price, so know both.
> - AWS now discourages Spot Fleet because its API is legacy. For new work use an **Auto Scaling group** or EC2 Fleet. Spot Fleet can still come in the exam.

---

## 9. Private, public and Elastic IP

| | Private IP | Public IP | Elastic IP |
|---|---|---|---|
| Reachable from | Inside the private network | Internet | Internet |
| Unique | Inside that network | Whole internet | Whole internet |
| After stop and start | Same | **Changes** | Same |

- **Private ranges:** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- Private machines reach the internet through a NAT device and an internet gateway.
- You cannot SSH to a private IP from home unless you have a VPN or similar connection.
- **Elastic IP** = a fixed public IPv4 that you hold until you release it. Limit is **5 per Region** by default, and it can be increased.
- It can be moved quickly to another instance if one fails.
- Best design is to avoid Elastic IPs. Use a **DNS name** or a **load balancer**.

**Cost:** every public IPv4 costs about $0.005 per hour (around $3.60 a month), used or not. Release Elastic IPs after a lab.

---

## 10. Placement groups

They control how instances are placed on AWS hardware.

| Strategy | Placement | Good | Bad | Use |
|---|---|---|---|---|
| **Cluster** | Close together in **one AZ** | Very fast network, low latency | If the AZ fails, all fail | HPC, fast big data jobs |
| **Spread** | Each instance on different hardware, can use many AZs | Lowest risk of failing together | Max **7 instances per AZ** per group | Small critical apps |
| **Partition** | Groups of racks, up to **7 partitions per AZ** | Hundreds of instances, rack failure affects one partition | App must understand partitions | **Hadoop, HDFS, HBase, Cassandra, Kafka** |
| **Precision time** | Hardware with accurate clock | Very accurate time | Special use only | Financial timestamps, distributed databases |

Cluster keeps everything close. Spread keeps everything apart. Partition keeps teams of servers apart.

---

## 11. Elastic Network Interface (ENI)

ENI = a virtual network card.

It can have: one primary private IPv4, secondary private IPv4s, Elastic IPs, one public IPv4, one or more security groups, and a MAC address.

- It is tied to **one AZ**.
- You can create it separately, attach it, detach it and move it to another instance in the same AZ.
- **Exam tip:** "Move the same private IP to a standby instance quickly" = move the **ENI**.
- An ENI created with the instance is deleted with it. An ENI that you create yourself stays.

---

## 12. EC2 Hibernate

RAM is saved to the root EBS volume, so the next start is fast and apps continue from where they were.

**Conditions**

- Root volume must be **EBS**, **encrypted**, and big enough to hold the RAM.
- RAM must be less than 150 GiB on Linux (16 GiB or less on Windows).
- Not for bare metal instances.
- Must be enabled at launch.
- Works with On-Demand, Reserved and Spot.
- Not supported for more than **60 days**.

```console
Before hibernate:
$ uptime
 10:21:05 up 1 min,  1 user,  load average: 0.10, 0.05, 0.01

After hibernate and start:
$ uptime
 10:24:40 up 2 min,  1 user,  load average: 0.02, 0.03, 0.00
```

Uptime continues and does not start from zero. This shows the OS was only frozen.

**Exam tip:** "Long start time, wants to keep memory state" = **Hibernate**.

---

## 13. Exam keywords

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

---

## 14. Security view

- **Open port 22 or 3389 to `0.0.0.0/0`** gets brute force attempts within minutes. Use Session Manager, or allow only your IP.
- **IMDS** (Instance Metadata Service, `169.254.169.254`) gives the role's temporary credentials to the instance. If the web app has an SSRF bug, an attacker can use it to steal them. **IMDSv2** needs a session token, which blocks most of these attacks. Set it to **Required**.
- **Least privilege role:** if a server is hacked, the attacker gets everything the role can do.
- **Do not put passwords in user data.** Anyone on the instance can read it through IMDS. Use Secrets Manager or SSM Parameter Store.
- **Detect:** VPC Flow Logs show `REJECT` traffic. GuardDuty can alert on SSH brute force, crypto mining and stolen role credentials.

---

## 15. Quick check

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

---

## 16. Glossary

| Term | Definition | Simple version |
|---|---|---|
| AMI | Template used to launch an instance | OS image |
| User data | Script that runs at first boot | Auto setup |
| Security group | Stateful virtual firewall for instances | Allow list |
| Stateful | Replies to allowed traffic are allowed automatically | Remembers the connection |
| Spot Instance | Spare EC2 capacity at a low price | Cheap but can go away |
| Elastic IP | Static public IPv4 | Fixed public address |
| ENI | Virtual network card | Network card you can move |
| Placement group | Controls placement on hardware | Close or far apart |
| IMDS | Service that gives an instance data about itself | Metadata at 169.254.169.254 |

**Full forms:** EC2 = Elastic Compute Cloud. AMI = Amazon Machine Image. EBS = Elastic Block Store. ENI = Elastic Network Interface. SSH = Secure Shell. RDP = Remote Desktop Protocol. SFTP = SSH File Transfer Protocol. HPC = High Performance Computing. OLTP = Online Transaction Processing. NAT = Network Address Translation. NACL = Network Access Control List. SSM = AWS Systems Manager. IMDS = Instance Metadata Service. SSRF = Server-Side Request Forgery. RI = Reserved Instance.
