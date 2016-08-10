The [SEED Manual](http://www.fdsn.org/publications/) provides guidelines for specifying unit names<sup>[1](#seed-rules)</sup>.  Furthermore there exist rules and rules and conventions for SI units<sup>[2](#si-references)</sup>.  Combining these with common conventions and proper grammar we define a set of rules for validating unit names in StationXML documents as follows:

* Use SI units, base or derivative, and their standard abbreviations whenever possible.  Spell out and do not abbreviate non-SI units.
* Exponents for powers are specified with <b>\*\*</b>, e.g. "M\*\*2".
* Use parentheses sparingly, only when FORTRAN-like precedence would not be correct.
* Unit definitions are singular, not plural.
* Unit prefixes should be spelled out if a base unit cannot be used, e.g. KILOMETERS.
* Unit names should not mix symbols and full names, use one or the other, e.g. use M/S or METER/SECOND but not METER/S or M/SECOND.
* Units should be compared case insensitive.  Historically, in SEED, they are upper case.

These rules are intended as conventions for the unit name values, not necessarily for the unit description values, which are typically more verbose.

## Common unit names

Below are the common unit names checked by the IRIS validator.  The values are between double quotes and are in a list format to reduce human error when transferring to code.  We expect this list to grow as needed and conform to the rules above.

    "METER", "M", "MILLIMETER", "NANOMETER",
    "M/S",
    "M/S**2"
    "SECOND", "S", "MICROSECOND", "NANOSECOND",
    "RADIAN", "RAD", "MICRORADIAN", "NANORADIAN",
    "RAD/S",
    "RAD/S**2",
    "KELVIN", "K",
    "CELSIUS",
    "CANDELA", "CD",
    "PASCAL", "PA", "KILOPASCAL", "HECTOPASCAL",
    "BAR", "MILLIBAR",
    "AMPERE", "A",
    "VOLT", "V",
    "OHM",
    "HERTZ", "HZ",
    "NEWTON", "N",
    "JOULE", "J",
    "TESLA", "T", "NANOTESLA",
    "STRAIN", "M/M", "MICROSTRAIN",
    "GAP",
    "REBOOT",
    "BIT",
    "BYTE",
    "PERCENT",
    "COUNT",
    "UNITLESS"

[As of 2016-05-06]
## SEED rules

From the SEED 2.4 (August 2012) Manual, Blockette 43, field 4 (unit name) description:

    The basic unit name, formatted as FORTRAN-like equations with all alphabetic
    characters in upper case. Specify exponents by the “**” format, and use parentheses
    sparingly — only when normal FORTRAN precedence would not be correct. Use the
    standard exponential notation (e.g., “1E-9” not “1*10**-9”) for powers of 10.
    Use SI units and their standard abbreviations whenever possible; spell out and
    do not abbreviate non-SI units. For reasons of convertibility, abbreviations
    are represented in uppercase although this is not SI convention.

    Units of ground motion are typically de ned as:
    Displacement M
    Velocity M/S
    Acceleration M/S**2


## SI References

Rules and style conventions from NIST: [http://physics.nist.gov/cuu/Units/checklist.html](http://physics.nist.gov/cuu/Units/checklist.html)

List of SI base and derivative units from NIST: [http://www.physics.nist.gov/cuu/Units/units.html](http://www.physics.nist.gov/cuu/Units/units.html)

Wikipedia page for SI units: [https://en.wikipedia.org/wiki/International_System_of_Units](https://en.wikipedia.org/wiki/International_System_of_Units)

  