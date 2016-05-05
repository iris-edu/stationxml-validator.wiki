The [SEED Manual](http://www.fdsn.org/publications/) provides guidelines for specifying unit names<sup>[1](#seedrules)</sup>.  Furthermore there exist rules and rules and conventions for SI units<sup>[2](#sirules)</sup>.  Combining these with common conventions and proper grammar we define a set of rules for validating unit names in StationXML documents as follows:

* Use SI units, base or derivative, and their standard abbreviations whenever possible.  Spell out and do not abbreviate non-SI units.
* Exponents for powers are specified with <b>\*\*</b>, e.g. "M\*\*2"
* Use parentheses sparingly, only when FORTRAN-like precedence would not be correct
* Unit definitions are singular, not plural
* Units should be compared case insensitive.  Historically, in SEED, they are upper case.

These rules are intended as conventions for the unit name values, not necessarily for the unit description values, which are typically more verbose.

<span id="seedrules" />
## SEED rules

From the SEED 2.4 (August 2012) Manual, Blockette 43, field 4 (unit name) description:

    The basic unit name, formatted as FORTRAN-like equations with all alphabetic characters in upper case.
    Specify exponents by the “**” format, and use parentheses sparingly — only when normal FORTRAN
    precedence would not be correct. Use the standard exponential notation (e.g., “1E-9” not “1*10**-9”)
    for powers of 10. Use SI units and their standard abbreviations whenever possible; spell out and do
    not abbreviate non-SI units. For reasons of convertibility, abbreviations are represented in uppercase
    although this is not SI convention.

    Units of ground motion are typically de ned as:
    Displacement M
    Velocity M/S
    Acceleration M/S**2


## References

<span id="sirules">Rules and style conventions from NIST/</span>: [http://physics.nist.gov/cuu/Units/checklist.html](http://physics.nist.gov/cuu/Units/checklist.html)

List of SI base and derivative units from NIST: [http://www.physics.nist.gov/cuu/Units/units.html](http://www.physics.nist.gov/cuu/Units/units.html)

Wikipedia page for SI units: [https://en.wikipedia.org/wiki/International_System_of_Units](https://en.wikipedia.org/wiki/International_System_of_Units)

  