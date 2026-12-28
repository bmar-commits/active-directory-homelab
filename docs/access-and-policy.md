# File sharing and Group Policy

## SMB and NTFS
Departmental shares and a common Company share were configured in the lab. Permissions were assigned to groups rather than individual users. The following is a sanitized representation of the design.

| Resource | Intended access |
|---|---|
| Company | Domain Users – read |
| HR | HR – modify |
| Accounting | Accounting – modify |
| IT | IT – modify |
| Help Desk | Help Desk – modify |
| Administrative access | Administrators and SYSTEM – full control on NTFS |

Effective remote access is constrained by both share and NTFS permissions. Inheritance was reviewed to remove broad inherited access from restricted folders while retaining administrative access. On a domain controller, regular user groups must not be confused with individual user accounts.

## Group Policy Preferences
Mapped drives are user-side preferences, not an additional type of storage. Example: `\\DC01\Company` mapped as a drive letter.
- Link drive-mapping policy at the appropriate user OU.
- Ensure relevant users can apply the GPO and the client computer can read the policy (Authenticated Users read, or equivalent delegated read).
- Use item-level targeting with departmental security group membership to select individual mappings.
- Use shared policy scope for common resources; use group targeting for departmental resources.
- Test using a standard user's session, not only the administrator.

Group policy targeting does not itself secure share contents. NTFS and SMB ACLs remain authoritative. Access-based enumeration is a possible follow-up for folder visibility.
