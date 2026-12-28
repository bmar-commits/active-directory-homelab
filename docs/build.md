# Build and configuration

## Virtual infrastructure
- KVM/QEMU virtual machines; Q35 machine type and VirtIO storage/guest drivers.
- Windows Server 2022 Evaluation domain controller.
- Windows 11 Pro clients; an initial workstation build was used for cloning preparation with Sysprep/OOBE to avoid duplicate identity.

## Domain setup
1. Assign DC01 a stable lab address and configure AD DS and DNS.
2. Promote it to the first domain controller in a new forest.
3. Configure clients to use the domain controller's DNS, verify the domain resolves, then join them to the domain.
4. Move client computer accounts from the default Computers container to Company/Computers.
5. Create departmental global security groups and user accounts under the relevant OUs; assign memberships.

Example domain: `corp.example`. Example account: `CORP\helpdesk01`. These are fictional identifiers, not login credentials.

DNS answers or forwards name-resolution queries. Client internet traffic still uses the network gateway directly; it does not transit the domain controller merely because the DC provides DNS.

## Administration
An OU is a policy and administration boundary; a security group represents access membership. Built-in Domain Admins is distinct from the departmental IT group. A distinct administrative account and delegated Help Desk permissions are recommended future hardening steps.
