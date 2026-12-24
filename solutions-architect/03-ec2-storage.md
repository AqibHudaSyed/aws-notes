# EC2 storage: EBS, snapshots, AMI, instance store and EFS

Command outputs are samples. Account IDs, resource IDs and IPs are examples, so yours will be different.

## At a glance

| Storage | What it is | Attached to | Data after stop | Use |
|---|---|---|---|---|
| **EBS** | Network disk | One instance (normally), **one AZ** | Stays | Boot disk, databases |
| **Instance store** | Disk inside the physical server | One instance | **Lost** | Cache, temporary data, highest I/O |
| **EFS** | Shared network file system (NFS) | Hundreds of Linux instances, **many AZs** | Stays | Shared files, WordPress |

- To move an EBS volume to another AZ or Region, use a **snapshot**.
- To encrypt an unencrypted volume, use a snapshot, then an **encrypted copy**.
- **AMI** = your own ready image, for faster boot.

---

## 1. EBS basics

EBS = Elastic Block Store. It works like an external hard drive, but connected through the network.

- Data stays even after the instance is stopped, or terminated if the volume is kept.
- It is locked to **one AZ**. A volume in `ap-south-1a` cannot be attached to an instance in `ap-south-1b`.
- One volume normally goes to one instance. One instance can have many volumes.
- It can be detached and attached to another instance quickly. This helps in failover.
- You choose size and IOPS in advance and pay for what you provision, not for what you use. You can increase later.
- A volume can also exist without being attached. You still pay for it.

**Exam tip: Delete on Termination**

| Volume | Default when the instance is terminated |
|---|---|
| Root volume | **Deleted** |
| Extra volumes | **Kept** |

"Keep the root data after termination" = turn off **Delete on Termination** for the root volume.

---

## 2. EBS snapshots

A snapshot is a backup of a volume at one point in time.

- You do not have to detach the volume, but it is recommended for clean data.
- snapshots are incremental. After the first one, only changed blocks are saved.
- You can create a volume from a snapshot in **any AZ** of the Region, and copy the snapshot to **another Region** (disaster recovery).
- Taking a snapshot uses I/O, so avoid busy hours.

```text
Volume in AZ a  ->  Snapshot  ->  New volume in AZ b
                       |
                       +->  Copy to another Region
```

| Feature | What it does | Remember |
|---|---|---|
| **Snapshot Archive** | Cheaper storage tier | Up to 75% cheaper, restore takes **24 to 72 hours** |
| **Recycle Bin** | Keeps deleted snapshots and AMIs for some time | Retention from 1 day to 1 year. Saves you from accidental delete |
| **Fast Snapshot Restore (FSR)** | Full speed from first use | No first use delay, but **expensive** |

---

## 3. AMI

AMI = Amazon Machine Image. It has the OS, software and settings needed to launch an instance.

- Types: **public** (from AWS), **your own**, **Marketplace** (made by vendors, sometimes paid).
- Boot is faster, because the software is already installed.
- An AMI belongs to **one Region**. Copy it to use it in another Region.
- Creating an AMI also creates EBS snapshots.

**Steps:** launch instance > install and configure > stop it (for clean data) > create image > launch new instances from it.

**User data or AMI?**

| | User data | AMI |
|---|---|---|
| Software is installed | At every first boot | Once, before |
| Boot time | Slow | Fast |
| Best mix | Small last minute settings | Heavy software |

Put heavy software in the AMI and small settings in user data. This helps a lot with Auto Scaling.

See also: [04-elb-and-asg.md](04-elb-and-asg.md)

---

## 4. Instance store

A disk physically inside the host server.

- Very high I/O. Some types reach millions of IOPS, much more than EBS.
- It is **ephemeral** (temporary). Data is lost on stop, hibernate, terminate or hardware failure. it survives a normal reboot.
- Use it for cache, buffer, scratch data.
- Backup and replication are your responsibility.

**Exam tip:** "Highest disk performance, data loss is fine" = **instance store**. "Data must be kept" = not instance store.

---

## 5. EBS volume types

| Type | Kind | Size | Max IOPS | Max throughput | Boot? | Use |
|---|---|---|---|---|---|---|
| **gp3** | General SSD | 1 GiB to 64 TiB | 80,000 | 2,000 MiB/s | Yes | Default choice |
| **gp2** | General SSD (old) | 1 GiB to 16 TiB | 16,000 | 250 MiB/s | Yes | Older setups |
| **io2 Block Express** | Provisioned IOPS SSD | 4 GiB to 64 TiB | 256,000 | 4,000 MiB/s | Yes | Critical databases, sub-millisecond latency |
| **io1** | Provisioned IOPS SSD (old) | 4 GiB to 16 TiB | 64,000 | 1,000 MiB/s | Yes | Older critical databases |
| **st1** | Throughput HDD | 125 GiB to 16 TiB | 500 | 500 MiB/s | **No** | Big data, data warehouse, logs |
| **sc1** | Cold HDD | 125 GiB to 16 TiB | 250 | 250 MiB/s | **No** | Rarely used data, lowest cost |

**gp2 or gp3?**

- gp3 always starts with 3,000 IOPS and 125 MiB/s. You can raise IOPS and throughput **separately from size**.
- gp2 IOPS are **linked to size**: 3 IOPS per GiB. Small volumes can burst to 3,000. The maximum of 16,000 comes at about 5,334 GiB.

**Only SSD types can be boot volumes.** HDD types (st1, sc1) cannot.

**IOPS or throughput?**
IOPS is how many reads and writes happen in a second. Databases need this. Throughput is how much data moves in a second. Big files and logs need this.

> **Note:** older material may still say gp3 has a maximum of 16,000 IOPS. The current limit is 80,000. In the exam, choose by use case and not only by the number.

---

## 6. EBS Multi-Attach

One volume attached to many instances at the same time.

- Only **io1 and io2**.
- Only in the **same AZ**.
- Up to **16 instances**.
- Every instance has full read and write access.
- Needs a **cluster-aware file system**. Normal XFS or EXT4 will not work safely.

---

## 7. EBS encryption

When a volume is encrypted, all of these are encrypted: data on the disk, data moving between the instance and the volume, all snapshots, and all volumes made from those snapshots.

- Uses **KMS** keys with AES-256.
- Almost no effect on speed.
- You do nothing extra. AWS handles encryption and decryption.

**How to encrypt an unencrypted volume**

```text
1. Unencrypted volume   -> create snapshot (unencrypted)
2. Copy the snapshot    -> turn on encryption (encrypted snapshot)
3. Create a new volume from the encrypted snapshot
4. Attach the new volume in place of the old one
```

Shortcut: when you create a volume from an unencrypted snapshot, you can turn on encryption there directly.

You cannot turn on encryption for an existing volume in place. An answer that says "enable encryption on the running volume" is wrong.

you can turn on **encryption by default** for the account in each Region. After that, every new volume is encrypted.

---

## 8. Amazon EFS

EFS = Elastic File System. A managed NFS that many instances use together.

- Works across **many AZs**, through one mount target in each AZ.
- **Linux only** (POSIX). It does not work with Windows.
- No capacity planning. It grows and shrinks automatically and you pay for what you use.
- Costs about 3 times more than gp2 per GB.
- Access is controlled by a security group. NFS uses port **2049**.
- Encryption at rest uses KMS.

**Exam tip:** shared file storage for **Windows** = **FSx for Windows File Server**, not EFS.

**Throughput modes**

| Mode | Meaning | Use |
|---|---|---|
| **Elastic** (recommended) | Goes up and down automatically | Unpredictable load |
| **Provisioned** | You fix the throughput | Known need |
| **Bursting** | Throughput grows with stored data | Load that matches size |

**Performance modes**

| Mode | Meaning |
|---|---|
| **General Purpose** (default) | Low latency. Web servers, CMS. The only choice with Elastic throughput |
| **Max I/O** | More parallel work, but higher latency. Big data |

**Storage classes**

| Class | For | Cost |
|---|---|---|
| Standard | Files used often | Highest storage cost |
| Infrequent Access (IA) | Files used rarely | Cheap to store, fee to read |
| Archive | Files used a few times a year | Cheapest to store |

A **lifecycle policy** moves files automatically, for example to IA after 30 days without use and to Archive after 90 days.

**Regional or One Zone?** Regional keeps data in many AZs and is for production. One Zone is cheaper and is for development.

**Simple test:** a file made on instance A is visible on instance B in another AZ.

```console
Instance A (AZ a):
$ echo "hello world" | sudo tee /mnt/efs/fs1/hello.txt
hello world

Instance B (AZ b):
$ cat /mnt/efs/fs1/hello.txt
hello world
```

---

## 9. EBS, EFS or instance store?

| Question | EBS | EFS | Instance store |
|---|---|---|---|
| Shared by many instances? | No (only io1, io2 Multi-Attach) | **Yes** | No |
| Many AZs? | No, one AZ | **Yes** | No |
| Windows? | Yes | **No** | Yes |
| Data after stop? | Kept | Kept | **Lost** |
| Capacity planning? | Yes | No | Fixed by instance type |
| Cost | Medium | High, but IA and Archive reduce it | Included in the instance price |

---

## 10. Exam keywords

| If the question says | Think |
|---|---|
| Move a volume to another AZ | **Snapshot**, then create a volume there |
| Copy a server to another Region | **Copy the AMI** |
| Shared files, Linux, many AZs | **EFS** |
| Shared files, Windows | **FSx for Windows** |
| Highest IOPS, temporary data | **Instance store** |
| Database needs more than 80,000 IOPS | **io2 Block Express** |
| Big data or logs, low cost, high throughput | **st1** |
| Rarely used, lowest cost block storage | **sc1** |
| Same volume on many instances | **io1 or io2 Multi-Attach**, same AZ |
| Snapshots cheaper, slow restore is fine | **Snapshot Archive** |
| Protect from accidental snapshot delete | **Recycle Bin** |
| No delay on first use of a restored volume | **Fast Snapshot Restore** |

---

## 11. Security view

- **Public snapshot = data leak.** If a snapshot is shared with everyone, anyone can make a volume from it and read all files. Turn on **Block public access for EBS snapshots**.
- An attacker with enough IAM permission may share a snapshot with their own account to steal data. In CloudTrail, watch for `ModifySnapshotAttribute`.
- Snapshots encrypted with the default AWS managed key cannot be shared with other accounts. This gives extra protection.
- **AMIs can hold secrets.** Remove SSH keys, passwords and `.aws` folders before you create an image.
- **EFS security group:** allow port 2049 only from the security group of your instances, never from `0.0.0.0/0`.
- Turn on encryption by default in every Region you use.

---

## 12. Lab: encrypt a volume and check the snapshot is private (30 min)

Run in CloudShell in `ap-south-1`. Your IDs will be different.

**Part A: Is encryption on by default?**

```console
$ aws ec2 get-ebs-encryption-by-default --query EbsEncryptionByDefault
false
```

If it says `true`, the next volume will already be encrypted. That is good for real life, but you will not see the "unencrypted" step.

**Part B: Unencrypted volume and snapshot**

```console
$ aws ec2 create-volume --size 1 --volume-type gp3 --availability-zone ap-south-1a --query "[VolumeId,Encrypted]"
[
    "vol-0aaa1111bbbb2222c",
    false
]

$ aws ec2 create-snapshot --volume-id vol-0aaa1111bbbb2222c --description "lab plain" --query "[SnapshotId,Encrypted]"
[
    "snap-0plain11112222333",
    false
]

$ aws ec2 wait snapshot-completed --snapshot-ids snap-0plain11112222333
```

The last command prints nothing. It only waits until the snapshot is ready.

**Part C: Encrypted copy and new volume in another AZ**

```console
$ aws ec2 copy-snapshot --source-region ap-south-1 --source-snapshot-id snap-0plain11112222333 --encrypted --description "lab encrypted"
{
    "SnapshotId": "snap-0enc444455556666"
}

$ aws ec2 wait snapshot-completed --snapshot-ids snap-0enc444455556666

$ aws ec2 create-volume --snapshot-id snap-0enc444455556666 --volume-type gp3 --availability-zone ap-south-1b --query "[VolumeId,Encrypted,AvailabilityZone]"
[
    "vol-0ddd3333eeee4444f",
    true,
    "ap-south-1b"
]
```

In one go you encrypted the data **and** moved it from AZ a to AZ b.

**Part D: Is the snapshot public?**

```console
$ aws ec2 describe-snapshot-attribute --snapshot-id snap-0enc444455556666 --attribute createVolumePermission --query CreateVolumePermissions
[]
```

`[]` means it is private. If you ever see `"Group": "all"`, the snapshot is **public**.

```console
$ aws ec2 enable-snapshot-block-public-access --state block-all-sharing
{
    "State": "block-all-sharing"
}
```

Now nobody can make a snapshot public in this Region by mistake.

**Clean up**

```console
$ aws ec2 delete-volume --volume-id vol-0aaa1111bbbb2222c
$ aws ec2 delete-volume --volume-id vol-0ddd3333eeee4444f
$ aws ec2 delete-snapshot --snapshot-id snap-0plain11112222333
$ aws ec2 delete-snapshot --snapshot-id snap-0enc444455556666
```

---

## 13. Quick check

1. Your instance in AZ a failed. How do you use its EBS data in AZ b?
2. You terminated an instance that had a root volume and one extra volume, with default settings. What is left?
3. WordPress runs on Linux instances in 3 AZs and needs shared images. Which storage?
4. Which two EBS types cannot be boot volumes?
5. Can you enable encryption on an existing unencrypted volume directly?

<details>
<summary>Answers</summary>

1. Take a snapshot and create a new volume from it in AZ b.
2. Only the extra volume.
3. EFS.
4. st1 and sc1.
5. No. Use a snapshot, then an encrypted copy, then a new volume.
</details>

---

## 14. Glossary

| Term | Definition | Simple version |
|---|---|---|
| EBS | Network block storage for EC2 | Network hard drive |
| IOPS | Input and output operations per second | How many reads and writes |
| Throughput | Amount of data moved per second | How much data |
| Snapshot | Point in time backup of a volume | Photo of the disk |
| Ephemeral | Temporary | Goes away |
| Multi-Attach | One volume on many instances | io1 and io2 only |
| Mount target | Network entry point of EFS in an AZ | Door in each AZ |
| Lifecycle policy | Rule that moves files to a cheaper class | Auto cost saving |

**Full forms:** EBS = Elastic Block Store. EFS = Elastic File System. NFS = Network File System. AMI = Amazon Machine Image. IOPS = Input/Output Operations Per Second. SSD = Solid State Drive. HDD = Hard Disk Drive. KMS = Key Management Service. AES = Advanced Encryption Standard. FSR = Fast Snapshot Restore. POSIX = Portable Operating System Interface. CMS = Content Management System.
