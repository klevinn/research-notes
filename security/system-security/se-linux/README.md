# 08 - SELinux

## Overview

Security-Enhanced Linux (SELinux) provides Mandatory Access Control (MAC) capabilities to strengthen security on Linux systems.

This topic builds on traditional Linux file permissions and introduces additional access control mechanisms.

## 1. UNIX/Linux File Permissions

Every file in a Linux filesystem has basic permission attributes:

- `r` - Read.
- `w` - Write.
- `x` - Execute or directory access.

Permissions are organised into three categories:

- `u` - User owner.
- `g` - Group owner.
- `o` - Others.

An example is:

```text
-rw-r--r--
```

This indicates:
- Owner: Read and write.
- Group: Read.
- Others: Read.

## 2. Discretionary Access Control (DAC)

Discretionary Access Control is the default Linux permission mechanism described in the lecture.

The owner of a resource can decide how it is shared by assigning permissions to users and groups.

Processes run using a user identity (UID), and file access is evaluated according to the process owner's permissions.

The lecture also discusses the privileged `root` account, which has extensive access under traditional DAC.

## 3. Mandatory Access Control (MAC)

MAC introduces additional access restrictions enforced by the operating system's security policy.

Unlike DAC, individual resource owners cannot independently override the mandatory security policy.

SELinux implements MAC to provide an additional layer of protection.

## 4. SELinux Security Contexts

SELinux assigns security context labels to resources and processes.

These labels help determine whether access should be permitted according to the active security policy.

The lecture covers security context components and how they relate to access decisions.

## 5. SELinux Access Evaluation

The lecture describes access evaluation involving both DAC and MAC.

Access must satisfy the relevant permissions under both mechanisms.

Passing DAC does not automatically mean that SELinux will allow the operation.

## 6. SELinux Policy and Modes

The lecture introduces SELinux policy and operating modes, including:

- **Enforcing:** Policy violations are denied and logged.
- **Permissive:** Policy violations are logged, but access is not blocked by SELinux.
- **Disabled:** SELinux is not enforcing its security policy.

## Key Takeaway

SELinux strengthens traditional Linux permissions by introducing mandatory access controls enforced through security policies and contexts.