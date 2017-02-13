# Description
Removes all objects of a certain type from the FIM Portal.
A check is builtin to not accidentally delete the built-in synchronisation account and the Portal administration account:
* fb89aefa-5ea1-47f1-8890-abe7797d6497
* 7fb2b853-24f0-4498-9534-4e10589723c4

# Parameters
## ObjectType

# Examples
Remove-ObjectsFromPortal -ObjectType "Person"