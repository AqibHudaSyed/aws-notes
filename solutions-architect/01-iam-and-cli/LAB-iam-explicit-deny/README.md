# Lab: explicit Deny wins over admin

**Goal:** prove that an explicit `Deny` stops an action even when the user has `AdministratorAccess`.

**Used:** IAM, S3, AWS CLI v2 on Ubuntu (WSL), Region `ap-south-1`

**User:** `aqib_dec`, with `AdministratorAccess`

The account ID is replaced with `111122223333`.

## 1. Create a bucket and upload a file

```console
$ aws s3 mb s3://saa-lab-iam-98025
make_bucket: saa-lab-iam-98025

$ echo "hello" > hello.txt

$ aws s3 cp hello.txt s3://saa-lab-iam-98025/
upload: ./hello.txt to s3://saa-lab-iam-98025/hello.txt

$ aws s3 ls s3://saa-lab-iam-98025
2026-12-27 18:58:07          6 hello.txt
```

## 2. Add a Deny policy to the user

IAM > IAM users > `aqib_dec` > Add permissions > Create inline policy > JSON. Policy name: `LabDenyDelete`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyDeleteInLabBucket",
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::saa-lab-iam-*/*"
    }
  ]
}
```

`s3:DeleteObject` works on objects, so the resource needs `/*` at the end. Without it, the policy does not match any file.

## 3. Try to delete the file

```console
$ aws s3 rm s3://saa-lab-iam-98025/hello.txt
delete failed: s3://saa-lab-iam-98025/hello.txt An error occurred (AccessDenied) when calling the DeleteObject operation: User: arn:aws:iam::111122223333:user/aqib_dec is not authorized to perform: s3:DeleteObject on resource: "arn:aws:s3:::saa-lab-iam-98025/hello.txt" with an explicit deny in an identity-based policy
```

![Delete blocked by an explicit deny](images/explicit-deny.png)

**How to read the error**

| Part | Meaning |
|---|---|
| `user/aqib_dec` | Who made the request |
| `s3:DeleteObject` | What was tried |
| `saa-lab-iam-98025/hello.txt` | On which resource |
| `explicit deny in an identity-based policy` | Why it failed |

## 4. Remove the policy and clean up

Remove `LabDenyDelete` from the user, wait about a minute, then delete the bucket.

```console
$ aws s3 rb s3://saa-lab-iam-98025 --force
delete: s3://saa-lab-iam-98025/hello.txt
remove_bucket: saa-lab-iam-98025
```

The same file is deleted this time, because the Deny is gone.

## What I learned

- An explicit `Deny` always wins over an `Allow`, even for an admin.
- The end of the error message tells what to fix:

| Error says | Reason | Fix |
|---|---|---|
| `with an explicit deny` | A policy has a Deny | Remove or change the Deny. Adding an Allow does not help |
| `because no identity-based policy allows` | Nothing allows the action | Add an Allow |
