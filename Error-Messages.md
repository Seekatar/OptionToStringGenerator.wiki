# Error and Warning Messages

## SEEK001 Missing or invalid regex parameter

Severity: Error

When using the `OptionRegex` attribute you must supply the `Regex` parameter. Also, it must be a valid regular expression. In the latter case, the error message will indicate why it is invalid.

## SEEK002 Multiple format attributes

Severity: Warning

Only one `Option*` attribute may be used on a property. This is a warning, and the last attribute will be used.

## SEEK003 No properties found

Severity: Warning

A class marked with `OptionsToString` has no public properties. Just the class name a `No properties to display` will be in the output.

## SEEK004 Member in Title not found

Severity: Warning

The `Title` property was used, but one of the members specified in the string was not found.

## SEEK005 Private classes can't be used

Severity: Warning

A class marked with `OptionsToString` is `private`

## SEEK006 Member not found on class

Severity: Error

An `OptionProperty*` attribute has the name of a property that doesn't exist on the type of the property

## SEEK007 Member not found on class

Severity: Error

An `OptionProperty*` attribute must have a non-empty first parameter (Name)

## SEEK008 Invalid Type for Property

Severity: Error

An `OptionProperty*` attribute is on a property that has an invalid type for the generator







