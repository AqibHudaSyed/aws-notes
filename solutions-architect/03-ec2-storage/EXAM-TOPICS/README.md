# Exam topics: EC2 storage

Notes: [EC2 storage](../README.md)

## EBS, snapshots and AMI

- EBS is a network disk tied to one AZ. Use a snapshot to move it to another AZ or Region.
- On termination the root volume is deleted and extra volumes are kept, by default.
- gp3: IOPS and size are separate. gp2: IOPS grow with size.
- io2 Block Express is for critical databases with very high IOPS.
- st1 is for big data and logs, sc1 for cold data. Neither can be a boot volume.
- Multi-Attach: only io1 and io2, same AZ, up to 16 instances, cluster-aware file system.
- To encrypt a volume: snapshot, encrypted copy, new volume. It cannot be done in place.
- Snapshot Archive is cheaper but takes 24 to 72 hours to restore. Recycle Bin protects from accidental delete.
- An AMI belongs to one Region. Copy it to use it in another Region.

## Instance store and EFS

- Instance store gives the highest I/O, but data is lost on stop, hibernate or terminate.
- EFS is shared storage for Linux over many AZs. It uses NFS on port 2049.
- For Windows shared storage choose FSx for Windows File Server.
- EFS lifecycle policies move old files to Infrequent Access and Archive to save cost.

## Keyword to answer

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

## Quick check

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
