# Troubleshooting notes

## Domain and DNS
- Verify the client's configured DNS points to the domain DNS server.
- Resolve the example domain with `nslookup corp.example`.
- Verify the computer is in the expected OU.

## Group membership did not take effect
The test account initially lacked expected access after a group change. A fresh logon/restart refreshed its access token and access then worked. Verify membership in AD and in the current session with `whoami /groups`.

## Missing mapped drives
A departmental test account did not receive a drive. Troubleshooting included reviewing user policy scope, security filtering, Authenticated Users read access and item-level targeting. Restoring appropriate user policy scope resolved mapping in the lab.

Useful commands from the affected user session:

```cmd
gpupdate /force
gpresult /r
gpresult /h "%USERPROFILE%\Desktop\gp-report.html"
whoami /groups
net use
```

Generating a report at the root of C: can be denied for a standard user; use a writable path. A successfully mapped drive does not imply access to other department shares.

## Next steps
- Install and use RSAT from an administrative workstation rather than routinely logging on to DC01.
- Delegate password reset and account unlock rights to a Help Desk group.
- Practice user lifecycle tasks and PowerShell AD cmdlets.
- Refine permissions using AGDLP and separate file service from the domain controller.
- Document password/lockout, workstation and removable-media policy validation.
- Add a second DC or file server only if justified by the learning goals.

These next steps are proposed, not represented as completed work.
