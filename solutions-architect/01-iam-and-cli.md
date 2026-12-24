# AWS basics, IAM and CLI

Command outputs are samples. Account IDs, resource IDs and IPs are examples, so yours will be different.

## At a glance

- A **Region** is a group of data centers in one area. An **Availability Zone (AZ)** is one or more separate data centers inside a Region.
- **IAM** controls who can sign in and what they can do. It is a **global** service.
- People use **users**. AWS services use **roles**. Permissions are written in **policies** (JSON).
- Always follow **least privilege**: give only the access that is needed.
- Three ways to use AWS: Console, CLI, SDK. CLI and SDK normally use access keys or temporary role credentials.
- Use the **root user** only for account setup and a few special tasks. Protect it with MFA.

---

## 1. AWS global infrastructure

| Term | Simple meaning | Remember |
|---|---|---|
| **Region** | A cluster of data centers in one location, like `ap-south-1` (Mumbai) | Most services work per Region |
| **Availability Zone (AZ)** | One or more data centers with their own power and network, like `ap-south-1a` | Usually 3 per Region, minimum 3, maximum 6 |
| **Edge location / Point of Presence** | Small sites near users that deliver content fast | 400+ worldwide, used by CloudFront |

AZs are separate, so a disaster in one should not take down another. They are joined by fast, low latency links.
This is why an app should run in 2 or more AZs. If one goes down, the other keeps working.

**Exam tip: how to choose a Region**

1. **Compliance:** law says the data must stay in a country.
2. **Latency:** stay close to your users.
3. **Service availability:** not every service is in every Region.
4. **Price:** it changes from Region to Region.

If the question mentions a legal data rule, compliance wins over everything else.

**Global vs Regional services**

| Global (no Region to select) | Regional |
|---|---|
| IAM, Route 53, CloudFront, WAF (when used with CloudFront) | EC2, Lambda, Elastic Beanstalk, Rekognition and most others |

**Common confusion:** if your EC2 instance has "disappeared", first check the Region at the top right of the console. You are probably looking at another Region.

---

## 2. IAM users and groups

- **IAM** = Identity and Access Management.
- **Root user:** created with the account. It has full power. Do not use it daily and never share it.
- **User:** one real person = one IAM user.
- **Group:** a collection of users, like `developers`.

**Rules to remember for groups**

- A group can contain **only users**. A group cannot contain another group.
- A user can be in many groups.
- A user can also be in no group. It is allowed, but not a good practice.

Give permissions to the group, not to each user one by one. When a person joins or leaves the team, you only change the group membership.

**Account alias:** a friendly name for the sign-in URL, in place of the 12 digit account ID. It must be unique.

**Tags:** key and value labels, like `Department = Engineering`. You can add them to most AWS resources.

**Multi-session:** you can turn on multi-session support and stay signed in to more than one account or user in the same browser.

---

## 3. IAM policies

A **policy** is a JSON document that says what is allowed or denied.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOneBucket",
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::my-demo-bucket/*"
    }
  ]
}
```

| Part | Meaning | Needed? |
|---|---|---|
| `Version` | Policy language version. Keep it `2012-10-17` | Use it always |
| `Id` | A name for the policy | Optional |
| `Sid` | A name for one statement | Optional |
| `Effect` | `Allow` or `Deny` | Yes |
| `Principal` | **Who** the policy applies to (account, user, role) | Only in resource policies, like an S3 bucket policy |
| `Action` | **What** API calls, like `s3:GetObject` | Yes |
| `Resource` | **On which** resource (ARN) | Yes in IAM policies |
| `Condition` | **When** it applies, like only from one IP or only with MFA | Optional |

Easy way to read a policy: **who** = Principal, **what** = Action, **on which** = Resource, **when** = Condition.

**Wildcard `*`**

- `"Action": "*"` with `"Resource": "*"` is the same as administrator access.
- `iam:Get*` covers every call that starts with Get, like `GetUser` and `GetGroup`.

**How a user gets permissions**

| Way | Meaning |
|---|---|
| From a group | User inherits the policies of every group they are in |
| Attached directly | A managed policy attached to that user |
| Inline policy | Written inside one user, group or role. It cannot be reused |

If a user is in `developers` and `audit`, they get the permissions of both. All of them add up.

**How AWS decides (exam topic)**

1. Everything is denied by default (implicit deny).
2. An `Allow` opens access.
3. An explicit `Deny` always wins, even if ten other policies allow it.

Example: a user has `AdministratorAccess`, but another policy denies `s3:DeleteBucket`. The user cannot delete the bucket.

**Common managed policies:** `AdministratorAccess` (everything), `IAMReadOnlyAccess` (can view IAM, cannot create or change).

---

## 4. Protecting accounts: password policy and MFA

**Password policy** options: minimum length, uppercase, lowercase, number, symbol, expiry (like 90 days), stop reuse of old passwords, allow users to change their own password. It helps against brute force attacks.

**MFA** (Multi-Factor Authentication) = password you **know** + device you **have**. A stolen password alone is not enough to sign in.

| MFA type | Example |
|---|---|
| Virtual MFA app | Google Authenticator, Authy |
| Security key or passkey (FIDO2) | YubiKey, or a passkey on your phone or laptop |
| Hardware TOTP token | Small key fob that shows a code |

- One security key can work for many root and IAM users.
- You can add up to **8 MFA devices** per root user or IAM user.

> **Note:** older material says "U2F security key". AWS now calls them passkeys and security keys (FIDO2). MFA is also **required** now for the root user on all account types.

Add a second MFA device on root. If you lose the only device, account recovery is slow.

---

## 5. Access keys, CLI and SDK

| Way to use AWS | What it is | Protected by |
|---|---|---|
| **Console** | Website | Password + MFA |
| **CLI** | Commands in a terminal | Access keys or temporary credentials |
| **SDK** | Library used inside code (Python, Java, Node.js and more) | Access keys or temporary credentials |

- **Access Key ID** is like a username. **Secret Access Key** is like a password.
- The secret is shown **only once**, when you create it.
- Never share keys, never put them in code, never push them to GitHub.
- The AWS CLI is open source and is built on the Python SDK (Boto).

**Check the CLI**

```console
$ aws --version
aws-cli/2.x.x Python/3.x.x Windows/11 exe/AMD64
```

If the version starts with 2, you are ready.

**Set up the CLI**

```console
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: ap-south-1
Default output format [None]: json
```

**Who am I?** Run this first whenever something looks wrong.

```console
$ aws sts get-caller-identity
{
    "UserId": "AIDACKCEVSQ6C2EXAMPLE",
    "Account": "111122223333",
    "Arn": "arn:aws:iam::111122223333:user/admin-user"
}
```

**List users**

```console
$ aws iam list-users
{
    "Users": [
        {
            "Path": "/",
            "UserName": "admin-user",
            "UserId": "AIDACKCEVSQ6C2EXAMPLE",
            "Arn": "arn:aws:iam::111122223333:user/admin-user",
            "CreateDate": "2026-12-25T06:10:00+00:00"
        }
    ]
}
```

The CLI has exactly the same permissions as the user in the console. If access is removed in IAM, the CLI also stops working.

**CloudShell:** a free terminal inside the AWS console. The CLI is already installed and it uses the permissions of the signed-in user, so no access key is needed. Files in your home folder are kept. It is not available in every Region.

---

## 6. IAM roles

A **role** is an identity with permissions, but without a password or permanent keys. It is **assumed** (used for some time) by a trusted service or user, and AWS gives **temporary credentials**.

| | User | Role |
|---|---|---|
| Made for | A person | EC2, Lambda, CloudFormation, another account |
| Credentials | Password, access keys (long term) | Temporary, change automatically |

A role has two parts:

1. **Trust policy:** who can use this role, for example the EC2 service.
2. **Permission policy:** what the role can do, for example read S3.

A user is like a permanent staff ID card. A role is like a visitor pass that expires on its own.

**Exam tip:** "EC2 or Lambda needs access to another AWS service" = **IAM role**. Any option that stores access keys on the server is wrong.

See also: [02-ec2.md](02-ec2.md)

---

## 7. IAM security tools

| Tool | Level | What it shows | Use it for |
|---|---|---|---|
| **Credentials report** | Whole **account** | CSV of all users: password age, MFA on or off, access key age and last use | Find users without MFA or with old keys |
| **Access Advisor** (tab may be called Last Accessed) | One **user**, group or role | Which services are allowed and when they were last used | Remove permissions nobody uses |

**IAM Access Analyzer** finds resources (like S3 buckets or roles) that are shared outside your account.

---

## 8. Best practices

1. Do not use root, except for account setup.
2. One person = one user. Never share credentials.
3. Give permissions through groups.
4. Set a strong password policy and turn on MFA.
5. Use roles for AWS services.
6. Use access keys only when needed, and rotate them.
7. Audit with the credentials report and Access Advisor.

---

## 9. Exam keywords

| If the question says | Think |
|---|---|
| Data must stay in one country | Choose Region by **compliance** |
| EC2 needs to read S3 securely | **IAM role** |
| List all users and their MFA or key status | **Credentials report** |
| Find unused permissions of a user | **Access Advisor** |
| Allow and Deny both match | **Deny wins** |
| Same permissions for many people | **Group** |
| Protect root user | **MFA**, no access keys, no daily use |

**Traps**

- IAM is global. Do not pick an answer that creates the same user in each Region.
- Groups cannot be nested.
- Security groups and IAM groups are totally different things. A security group is a firewall.

---

## 10. Security view

- **Attack:** leaked access keys on GitHub are found by bots very fast. They are often used to start costly EC2 instances for crypto mining.
- **Prevent:** roles in place of keys, MFA, least privilege, no root access keys.
- **Detect:** CloudTrail records API calls. Watch for `ConsoleLogin` by root, `CreateAccessKey`, `CreateUser` and `AttachUserPolicy`.
- **If a key leaks:** make the key inactive first, check CloudTrail for what it did, remove anything created by it, then delete the key.

---

## 11. Lab: least privilege and AccessDenied (45 min)

**Goal:** a user can read one S3 bucket and do nothing else.

**Part A: Secure the account (console)**

1. Sign in as root. Turn on MFA in **Security credentials**. Check that root has no access keys.
2. Root > **Account** > activate **IAM user and role access to billing information**.
3. **Billing and Cost Management > Budgets** > create a **Zero spend budget** and a monthly budget of $5.
4. Create the user `admin-user` in a group `admins` with `AdministratorAccess`. Turn on MFA for it. Sign out of root and use this user from now on.

**Part B: Create the bucket and file (CloudShell, as admin)**

Bucket names are unique in the world, so change the number at the end.

```console
$ aws s3 mb s3://saa-lab-iam-84721
make_bucket: saa-lab-iam-84721

$ echo "hello" > hello.txt
$ aws s3 cp hello.txt s3://saa-lab-iam-84721/
upload: ./hello.txt to s3://saa-lab-iam-84721/hello.txt
```

**Part C: Create the policy and user (console)**

IAM > Policies > Create policy > JSON. Name it `LabReadOneBucket`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListThisBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::saa-lab-iam-84721"
    },
    {
      "Sid": "ReadObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::saa-lab-iam-84721/*"
    }
  ]
}
```

`ListBucket` works on the **bucket** ARN. `GetObject` works on the **objects**, so it needs `/*`.
Missing the `/*` is a very common mistake. It gives AccessDenied on `GetObject`.

Create the user `lab-s3-reader` without console access, attach `LabReadOneBucket`, then create an access key for CLI use.

**Part D: Test it (your laptop)**

```console
$ aws configure --profile lab
AWS Access Key ID [None]: <lab user key>
AWS Secret Access Key [None]: <lab user secret>
Default region name [None]: ap-south-1
Default output format [None]: json

$ aws s3 ls s3://saa-lab-iam-84721 --profile lab
2026-12-25 12:05:10          6 hello.txt

$ aws s3 rm s3://saa-lab-iam-84721/hello.txt --profile lab
delete failed: s3://saa-lab-iam-84721/hello.txt An error occurred (AccessDenied) when calling the DeleteObject operation: User: arn:aws:iam::111122223333:user/lab-s3-reader is not authorized to perform: s3:DeleteObject on resource: "arn:aws:s3:::saa-lab-iam-84721/hello.txt" because no identity-based policy allows the s3:DeleteObject action
```

Read the error in this order: **who** (`user/lab-s3-reader`), **what** (`s3:DeleteObject`), **on which** (`hello.txt`), **why** (no policy allows it, so implicit deny).

**Part E: Audit**

IAM > **Credential report** > Download. Check the columns `mfa_active` and `access_key_1_active` for each user.

**Clean up (as admin)**

```console
$ aws s3 rb s3://saa-lab-iam-84721 --force
delete: s3://saa-lab-iam-84721/hello.txt
remove_bucket: saa-lab-iam-84721
```

Delete the access key, the user `lab-s3-reader` and the policy `LabReadOneBucket`.

---

## 12. Quick check

1. Charles is in two groups. One allows `s3:DeleteObject`, the other has an explicit deny for it. Can he delete?
2. An app on EC2 must write to S3. What do you attach?
3. Which tool shows users who have not turned on MFA?
4. Can you put the group `devs` inside the group `all-staff`?
5. A French company must keep data in France. What decides the Region?

<details>
<summary>Answers</summary>

1. No. Explicit deny always wins.
2. An IAM role with permission to write to that bucket.
3. IAM credentials report.
4. No. Groups contain only users.
5. Compliance.
</details>

---

## 13. Glossary

| Term | Definition | Simple version |
|---|---|---|
| Region | A geographic area with a cluster of data centers | City level location |
| AZ | One or more isolated data centers in a Region | Separate building |
| Policy | JSON document that defines permissions | Rule sheet |
| Principal | The identity that makes a request | Who |
| Inline policy | Policy written inside one identity | Cannot be reused |
| Role | Identity with temporary credentials | Visitor pass |
| Least privilege | Give only the access that is needed | No extra access |
| Implicit deny | Denied because nothing allows it | Default no |
| Explicit deny | Denied by a Deny statement | Final no |
| CloudShell | Browser terminal in the AWS console | Ready made CLI |

**Full forms:** IAM = Identity and Access Management. AZ = Availability Zone. MFA = Multi-Factor Authentication. CLI = Command Line Interface. SDK = Software Development Kit. ARN = Amazon Resource Name. STS = Security Token Service. TOTP = Time-based One-Time Password. FIDO = Fast IDentity Online. WAF = Web Application Firewall. API = Application Programming Interface.
