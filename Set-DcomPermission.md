# Description
Sets the Dcom permissions required for FIM SSPR.<br />
Written by Brad Turner (bturner@ensynch.com)<br />
Blog: http://www.identitychaos.com<br />
Inspired by Karl Mitschke's post:<br />
http://unlockpowershell.wordpress.com/2009/11/20/script-remote-dcom-wmi-access-for-a-domain-user


# Parameters
## Principal
Principal to grant the permission. Can be either a user or a group.

## Computers
Computers to set the permissions on.

# Examples
Set-DcomPermission -Principal "DOMAIN\FIM PasswordSet" -Computers ('fimsyncprimary', 'fimsyncstandby')