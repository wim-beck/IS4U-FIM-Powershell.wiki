# Synopsis
Start the FimDelta application to select which objects are saved to ConfigurationDelta2.xml

# Syntax
`Start-FimDelta [-Path] <String> [<CommonParameters>]`

# Description
Starts the FimDelta application where the user can choose which resources are to be saved to the
ConfigurationDelta2.xml. These resources are created after a compare between two configurations
and are placed in a file called ConfigurationDelta.xml. 
The ConfigurationDelta2.xml, if created, is used for Import-Delta to import all the chosen resources.
When nothing is saved to ConfigurationDelta2.xml, the ConfigurationDelta.xml is used instead for import.

# Parameters

## Path


Property | Value
--- | ---
Type | String
Required | true
Position | 1
Default value | 
Accept pipeline input | false

# Examples
`Start-FimDelta -Path "C:\"`
