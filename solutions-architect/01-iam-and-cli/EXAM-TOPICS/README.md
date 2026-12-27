# Exam topics: IAM and CLI

Notes: [IAM and CLI](../README.md)

## AWS global infrastructure

- Choose a Region by compliance first, then latency, service availability and price.
- A Region has at least 3 AZs. AZs are separate, so use 2 or more for high availability.
- IAM, Route 53 and CloudFront are global. EC2 and most other services are regional.
- Edge locations deliver content close to users and are used by CloudFront.

## IAM and CLI

- A group contains only users. No nested groups. A user can be in many groups.
- Policy parts: Effect, Principal, Action, Resource, Condition.
- Everything is denied by default. An Allow opens access. An explicit Deny always wins.
- `s3:ListBucket` works on the bucket ARN. `s3:GetObject` and `s3:DeleteObject` need `/*`.
- AWS services get access through an IAM role, never through saved access keys.
- A role has a trust policy (who can use it) and a permission policy (what it can do).
- Credentials report is for the whole account. Access Advisor is for one user, group or role.
- Root user: MFA on, no access keys, no daily use.

## Keyword to answer

| If the question says | Think |
|---|---|
| Data must stay in one country | Choose Region by **compliance** |
| EC2 needs to read S3 securely | **IAM role** |
| List all users and their MFA or key status | **Credentials report** |
| Find unused permissions of a user | **Access Advisor** |
| Allow and Deny both match | **Deny wins** |
| Same permissions for many people | **Group** |
| Protect root user | **MFA**, no access keys, no daily use |

## Traps

- IAM is global. Do not pick an answer that creates the same user in each Region.
- Groups cannot be nested.
- Security groups and IAM groups are totally different things. A security group is a firewall.

## Quick check

1. A user is in two groups. One allows `s3:DeleteObject`, the other has an explicit deny for it. Can the user delete?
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
