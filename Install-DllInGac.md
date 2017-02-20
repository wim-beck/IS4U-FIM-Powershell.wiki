# Synopsis
Installs the given dll in the Global Assembly Cache (C:\Windows\Assembly).
# Syntax
`Install-DllInGac [-Dll] <String> [<CommonParameters>]`
# Description
Installs the given dll in the Global Assembly Cache (C:\Windows\Assembly).
# Parameters
## Dll
Property | Value
--- | ---
Type | String
Required | true
Position | 1
Default value | 
Accept pipeline input | false

# Examples
Install-DllInGac -Dll IS4U.ActivityLibrary.dll