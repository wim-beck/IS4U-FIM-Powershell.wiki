# Description
Search for an object in the FIM portal and display his properties. This function searches Person objects
by AccountName by default. It is possible to provide another object type or search attribute 
by providing the Attribute and ObjectType parameters.

# Parameters
## Value

## Attribute

## ObjectType

## Filter

# Examples
Get-FimObject is4u.admin<br />
Get-FimObject -Attribute DisplayName -Value "IS4U Administrator"<br />
Get-FimObject -Attribute DisplayName -Value Administrators -ObjectType Set

