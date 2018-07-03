# Enumeration Base Class

## Notes

* Can be inherited by a child enumeration using the Extend method.
* Can have values appended by the current enumeration using the Append method.  (This modifies the current class definition.)
* Optional reflection feature allows reverse look-ups to find key definitions.  This is activated by the CreateReflection method.

# Properties

## Static members

### data

The "_data" table member contains the actual enumeration definitions and queries to it can be accomplished using square bracket syntax and passing in a single parameter.

### reflect

This optional table allows a reverse query to be accomplished by passing a value in using square bracket syntax.  The key that corresponds to that value will be returned.

## Methods

### Constructor

Requires at least one parameter.  The first parameter is the "empty" member that assigns a value to represent that no valid member is there.  Any additional parameters are actual enumeration values assigned sequentially in the order listed.

### CreateReflection

Creates a reflection table within the static space of the current class.  Once created, queries may be directed to the "_reflect" table member.

### Append
Appending items to the current class definition is accomplished using the append method.  It allows enumerations to be created in an empty state.