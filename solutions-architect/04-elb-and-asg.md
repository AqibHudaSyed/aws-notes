# High availability and scalability: ELB and ASG

Command outputs are samples. Account IDs, resource IDs and IPs are examples, so yours will be different.

## At a glance

- **Load balancer (ELB)** = one address in front of many servers. It sends traffic only to healthy ones.
- **ALB** = HTTP and HTTPS, smart routing. **NLB** = TCP and UDP, very fast, static IP. **GWLB** = send all traffic through firewalls.
- **Auto Scaling group (ASG)** = adds and removes EC2 instances automatically and replaces unhealthy ones.
- ELB and ASG together, in many AZs, give a highly available and scalable app.
- Servers should accept traffic **only from the load balancer's security group**.

---

## 1. Scalability and high availability

| Term | Meaning | EC2 example | Words used |
|---|---|---|---|
| **Vertical scaling** | Bigger machine | `t3.micro` to `t3.large` | Scale **up** / **down** |
| **Horizontal scaling** (elasticity) | More machines | 1 instance to 5 instances | Scale **out** / **in** |
| **High availability (HA)** | Runs in at least 2 AZs, survives loss of one | ASG and ELB in many AZs | Multi-AZ |

- Vertical scaling is common for databases (RDS, ElastiCache). It has a hardware limit.
- Horizontal scaling is common for web apps. The app must be able to run on many servers.

Simple example: replacing one small server with a big one is vertical scaling. Adding four more servers is horizontal scaling. Placing them in two AZs gives high availability.

---

## 2. Why use a load balancer?

- One entry point (DNS name) for users.
- Spreads traffic over many servers.
- **Health checks:** stops sending traffic to failed servers.
- HTTPS (SSL/TLS) handling in one place.
- Sticky sessions, many AZs, separate public and private traffic.
- Managed by AWS: upgrades, maintenance and availability are their job.

**Health check** = the load balancer calls a port and path, like HTTP `:80/health`. If the answer is not OK (usually `200`), the target is unhealthy and gets no traffic.

**Four types**

| Type | Layer | Protocols | Remember |
|---|---|---|---|
| **ALB** (Application) | 7 | HTTP, HTTPS, WebSocket | Routing by path, host, query, header |
| **NLB** (Network) | 4 | TCP, UDP, TLS | Millions of requests per second, static IP |
| **GWLB** (Gateway) | 3 | IP packets (GENEVE) | Third party firewalls |
| **CLB** (Classic) | 4 and 7 | HTTP, HTTPS, TCP, SSL | Old, do not use for new work |

A load balancer can be **internet-facing** (public) or **internal** (private).

**Security group chaining**

```text
Internet --> [alb-sg: allow 80, 443 from 0.0.0.0/0] --> ALB
ALB      --> [web-sg: allow 80 from alb-sg only]    --> EC2
```

Users cannot skip the load balancer and open the EC2 IP directly.

See also: [02-ec2.md](02-ec2.md)

---

## 3. Application Load Balancer (ALB)

Layer 7. It understands HTTP, so it can look inside the request.

**Main parts**

| Part | Meaning |
|---|---|
| **Listener** | Port and protocol it listens on, like HTTP 80 |
| **Rule** | If the condition matches, do the action |
| **Target group** | Servers that receive the traffic. Health checks are set here |

**Route by**

| Condition | Example |
|---|---|
| Path | `/users` to group A, `/search` to group B |
| Host name | `one.example.com` to A, `other.example.com` to B |
| Query string | `?Platform=Mobile` to A |
| Header, HTTP method, source IP | Special cases |

**Rule actions:** forward to a target group, redirect (HTTP to HTTPS), or send a fixed response (like a 404 text). The rule with the **lowest number** has the highest priority. The default rule is used last.

**Targets:** EC2 instances (also from an ASG), ECS tasks, Lambda functions, private IP addresses (even servers in your own data center).

**Good to know**

- One ALB can serve many apps. This is great for **microservices and containers (ECS)**.
- Supports HTTP/2 and WebSocket.
- You get a fixed **DNS name**, not a fixed IP.
- an ALB needs at least 2 AZs.

**Exam tip: client IP.** The server sees the private IP of the ALB, not the user's IP. The real details are in headers:

| Header | Has |
|---|---|
| `X-Forwarded-For` | Client IP |
| `X-Forwarded-Port` | Port the client used to reach the load balancer, like 443 |
| `X-Forwarded-Proto` | Protocol the client used: HTTP or HTTPS |

If every request in the web server log has the same private IP, that is the ALB. Check `X-Forwarded-For` for the real user.

---

## 4. Network Load Balancer (NLB)

Layer 4. For **TCP, UDP and TLS** with extreme performance.

- Millions of requests per second with very low latency.
- **One static IP per AZ**, and you can use your own **Elastic IP**.
- Targets: EC2 instances, private IPs, or **an ALB**.
- Health checks can use TCP, HTTP or HTTPS.

**NLB in front of ALB:** the NLB gives fixed IPs, the ALB gives HTTP rules.

**Exam tip:** "Customer firewall must allow only 2 or 3 fixed IPs" = **NLB**.

**Security group:** attach one when you create the NLB. if you create it without any security group, you cannot add one later.

**Common problem:** targets stay unhealthy when the EC2 security group does not allow the NLB's security group. Add that rule and they become healthy.

---

## 5. Gateway Load Balancer (GWLB)

Sends **all network traffic through third party security appliances** before it reaches the app.

```text
Users -> GWLB -> Firewall / IDS / IPS instances -> GWLB -> Application
```

- Layer 3 (IP packets).
- It has two jobs: one entry and exit for traffic, and load balancing over the appliances.
- Bad traffic is dropped by the appliance. The app does not notice anything.
- Targets: EC2 instances or private IPs.
- **Exam tip:** "GENEVE protocol, port 6081" or "inspect all traffic with a third party firewall" = **GWLB**.

---

## 6. Sticky sessions

The same client goes to the same server every time. Use it when login or cart data is stored on the server.

**Risk:** some servers can get more load than others.

| Cookie type | Made by | Name |
|---|---|---|
| **Duration-based** | Load balancer | `AWSALB` (ALB), `AWSELB` (CLB) |
| **Application-based** | Your app, or the ALB | Your own name, or `AWSALBAPP` |

- Do not use the names `AWSALB`, `AWSALBAPP` or `AWSALBTG` for your own cookie. They are reserved.
- You set it on the **target group**. Duration is 1 second to 7 days.
- NLB stickiness does not use cookies. It uses the **source IP**.

**Better design:** keep sessions in ElastiCache or DynamoDB. Then any server can handle any user.

---

## 7. Cross-zone load balancing

Example: AZ 1 has 2 instances, AZ 2 has 8 instances. Each AZ receives 50% of the traffic.

| | Each instance in AZ 1 | Each instance in AZ 2 |
|---|---|---|
| **On** | 10% | 10% |
| **Off** | 25% | 6.25% |

| Load balancer | Default | Charge for data between AZs |
|---|---|---|
| **ALB** | **On** (can be turned off per target group) | No |
| **NLB, GWLB** | **Off** | Yes, if you turn it on |
| **CLB** | Off | No |

---

## 8. SSL/TLS certificates

- A certificate encrypts data between the client and the load balancer (**in transit**).
- TLS is the new version of SSL. People still say SSL.
- Certificates expire and must be renewed. **ACM** (AWS Certificate Manager) manages them. You can also import your own.
- **SSL termination:** HTTPS ends at the load balancer. After that, traffic to EC2 can be HTTP inside the VPC.
- An HTTPS listener needs one default certificate, and you can add more.
- A **security policy** decides which TLS versions are allowed.

**SNI (Server Name Indication)**

The client tells the host name at the start of the TLS handshake, so the load balancer can pick the right certificate. This allows **many websites with different certificates on one load balancer**.

| | Many certificates with SNI? |
|---|---|
| ALB, NLB, CloudFront | **Yes** |
| CLB | No, one certificate only. You need one CLB per site |

---

## 9. Connection draining / deregistration delay

Before a server is removed, it gets time to finish the requests already running. New requests go to other servers.

- **CLB** name: Connection Draining. **ALB and NLB** name: **Deregistration Delay**.
- 1 to 3,600 seconds, default **300**. Set 0 to turn it off.
- Short requests: use a low value like 30. Long uploads: use a high value.

---

## 10. Auto Scaling group (ASG)

An ASG keeps the right number of EC2 instances running.

- **Scale out** = add. **Scale in** = remove.
- Registers new instances with the load balancer automatically.
- Replaces unhealthy instances.
- The ASG is **free**. You pay for the EC2 instances and other resources.

| Setting | Meaning | Example |
|---|---|---|
| Minimum | Never go below | 2 |
| Desired | How many now | 4 |
| Maximum | Never go above | 7 |

**Launch template** = what to launch: AMI, instance type, user data, EBS, security groups, key pair, IAM role. The old **launch configuration** is deprecated.

**Exam tip: health checks.** By default an ASG checks only the EC2 status (is the machine running). If the app has crashed but the machine is fine, it is **not** replaced. Turn on **ELB health checks** in the ASG to fix this.

**Instance keeps getting terminated and created again?** The health check is failing. Check the security group and the user data script.

---

## 11. Scaling policies

| Policy | How it works | Use |
|---|---|---|
| **Target tracking** | Keep a metric near a value, like CPU at 40% | Easiest, use this first |
| **Step scaling** | Different change for different alarm levels, like +1 or +10 | More control |
| **Simple scaling** | One alarm, one change, then cooldown | Old way |
| **Scheduled** | At a fixed time, like Friday 5 PM | Known event |
| **Predictive** | Uses past data and machine learning to scale before the load | Repeating pattern |

**Good metrics**

| Metric | When |
|---|---|
| `CPUUtilization` | Most apps |
| `RequestCountPerTarget` | You know how many requests one server can handle |
| Average network in / out | Heavy uploads and downloads |
| Custom metric | App specific, sent to CloudWatch |

Target tracking creates two **CloudWatch alarms**. Example with target 40%: `AlarmHigh` fires when CPU is above 40 for 3 minutes, `AlarmLow` when it is below 28 for 15 minutes. Scale out is fast and scale in is slow. This is on purpose, to protect availability.

**Cooldown:** after a scaling action the ASG waits, by default **300 seconds**, so that metrics can settle.

> **Note:** cooldown is mainly for **simple scaling**. Target tracking and step scaling do not wait for cooldown to scale out. They use **instance warmup**: a new instance's metrics are not counted until it is ready.

**Scale faster:** use a ready AMI, and turn on **detailed monitoring** (metrics every 1 minute).

See also: [03-ec2-storage.md](03-ec2-storage.md)

---

## 12. Exam keywords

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

---

## 13. Security view

- **Close the direct path.** If EC2 allows port 80 from everywhere, an attacker can skip the ALB and its WAF. Allow only `alb-sg`.
- Put EC2 in **private subnets**. Only the ALB should be public.
- **Redirect HTTP to HTTPS** and use a modern TLS security policy.
- Add **AWS WAF** to the ALB for SQL injection, XSS and rate limiting. WAF works with ALB, not with NLB.
- `X-Forwarded-For` can be faked by the client. Do not use it alone for security decisions.
- Turn on **ALB access logs** (saved to S3). They show client IP, path and response code, which helps in investigation.
- Set a sensible ASG **maximum**. In a DDoS attack, unlimited scaling means a very big bill.
- A hacked instance in an ASG: detach it and isolate it with a closed security group. Do not terminate it first, or the evidence is lost.

---

## 14. Lab: ALB + ASG with security group chaining (1 hour)

The role `lab-ec2-ssm-role` comes from the lab in [02-ec2.md](02-ec2.md).

**Part A: Two security groups**

| Name | Inbound rule |
|---|---|
| `lab-alb-sg` | HTTP 80 from `0.0.0.0/0` |
| `lab-asg-web-sg` | HTTP 80 from **`lab-alb-sg`** only |

**Part B: Launch template `lab-web-template`**

Amazon Linux 2023, `t3.micro`, no key pair, security group `lab-asg-web-sg`, IAM instance profile `lab-ec2-ssm-role`, metadata V2 only. User data:

```bash
#!/bin/bash
dnf install -y httpd
systemctl enable --now httpd
echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
```

**Part C: Target group and ALB**

1. Target group `lab-tg`: type Instances, HTTP 80, health check path `/`. Do not register any target.
2. ALB `lab-alb`: internet-facing, choose at least 2 AZs, security group `lab-alb-sg` only (remove the default one), listener HTTP 80 to `lab-tg`.

**Part D: ASG `lab-asg`**

1. Use `lab-web-template` and choose the same AZs as the ALB.
2. Attach to the existing target group `lab-tg`.
3. Turn on **Elastic Load Balancing health checks**.
4. Desired 2, Min 1, Max 3.
5. Add a target tracking policy: average CPU, target 40.

Wait until both targets are **healthy** in `lab-tg`.

**Part E: Test load balancing and the security group**

```console
$ curl http://lab-alb-123456789.ap-south-1.elb.amazonaws.com
<h1>Hello World from ip-172-31-5-10.ap-south-1.compute.internal</h1>

$ curl http://lab-alb-123456789.ap-south-1.elb.amazonaws.com
<h1>Hello World from ip-172-31-20-44.ap-south-1.compute.internal</h1>

Now try the EC2 public IP directly:
$ curl --max-time 5 http://13.233.10.20
curl: (28) Connection timed out after 5002 milliseconds
```

The name changes, so load balancing works. The direct IP times out, so the chaining works.

**Part F: Self healing**

Terminate one instance yourself. In **ASG > Activity**, a new one is launched in a few minutes.

**Part G: Auto scaling**

Connect to an instance with Session Manager and keep its CPU busy:

```console
sh-5.2$ yes > /dev/null &
sh-5.2$ yes > /dev/null &
```

After some minutes, check **ASG > Activity**. The group should scale out if the **average** CPU of all instances goes above 40%. Then stop the load:

```console
sh-5.2$ pkill yes
```

Scale in takes around 15 minutes or more.

**Clean up, in this order**

1. Delete the **ASG** first. If you only terminate the instances, the ASG will create them again.
2. Delete the ALB, because it is charged every hour.
3. Delete the target group and launch template.
4. Delete `lab-asg-web-sg` first, then `lab-alb-sg`, because the first one refers to the second.

---

## 15. Quick check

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

---

## 16. Glossary

| Term | Definition | Simple version |
|---|---|---|
| Load balancer | Spreads traffic over many servers | Traffic police |
| Target group | Set of servers behind a load balancer | Server list |
| Listener | Port and protocol the load balancer waits on | Front door |
| Health check | Test to see if a target works | Are you alive? |
| Sticky session | Same client goes to the same target | Fixed counter |
| SNI | Host name sent in the TLS handshake | Which site do you want? |
| Deregistration delay | Time to finish running requests | Finish, then leave |
| Launch template | Settings used to create instances | Blueprint |
| Cooldown | Wait after a scaling action | Pause |
| Warmup | Time before a new instance's metrics count | Getting ready |

**Full forms:** ELB = Elastic Load Balancing. ALB = Application Load Balancer. NLB = Network Load Balancer. GWLB = Gateway Load Balancer. CLB = Classic Load Balancer. ASG = Auto Scaling Group. HA = High Availability. SSL = Secure Sockets Layer. TLS = Transport Layer Security. SNI = Server Name Indication. ACM = AWS Certificate Manager. IDS = Intrusion Detection System. IPS = Intrusion Prevention System. GENEVE = Generic Network Virtualization Encapsulation. WAF = Web Application Firewall. XSS = Cross-Site Scripting. DDoS = Distributed Denial of Service.
