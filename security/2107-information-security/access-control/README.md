# Access Control

## Core concepts

Access control determines which subjects can perform which operations on which objects.

- **Principal:** an identity, such as a human user or service account.
- **Subject:** an active entity acting on behalf of a principal.
- **Object:** a resource being accessed.
- **Operation:** an action such as read, write, or execute.
- **Reference monitor:** a mechanism that mediates access requests.

A secure system should enforce least privilege, compartmentalisation, and separation of duties.

## Access control models

### Discretionary Access Control (DAC)

The owner of an object can decide who receives access rights, subject to system rules.

### Mandatory Access Control (MAC)

A system-wide policy determines access rights. Individual users cannot freely override the policy.

### Role-Based Access Control (RBAC)

Permissions are assigned to roles associated with job functions. Users receive permissions through their assigned roles. Roles should be designed around least privilege.

## Access control matrix

An access control matrix represents which subjects have which rights over which objects. It can be large and impractical to store directly.

Two common representations are:
- **Access Control Lists (ACLs):** permissions are associated with each object and list which subjects can access it.
- **Capabilities:** permissions are represented by tokens or records held by subjects, specifying which objects and operations they may access.

## Unix file permissions

Traditional Unix permissions define read, write, and execute rights for:
- The file owner.
- The owning group.
- Other users.

The system evaluates the relevant permission class according to ownership and group membership. Additional mechanisms such as ACLs can express more detailed policies.

## Privilege levels and information-flow models

Protection rings represent different privilege levels. More privileged components should be carefully isolated because a compromise at a high privilege level can affect the wider system.

Two classic information-flow models are:

- **Bell-LaPadula:** focuses on confidentiality. The simplified rules are no read up and no write down.
- **Biba:** focuses on integrity. The simplified rules are no write up and no read down.

These models address different security objectives and should not be confused.

## Controlled invocation and privilege elevation

A privileged program may act as a bridge between a less privileged user and a protected resource. The bridge must validate requests and perform only the operations required.

In Unix-like systems, real and effective user IDs influence the permissions checked for a process. Set-user-ID mechanisms can cause a program to run with the file owner's effective identity. Vulnerabilities in privileged programs can therefore have serious consequences.
