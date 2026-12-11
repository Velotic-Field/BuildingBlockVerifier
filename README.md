
PTCSC.BuildingBlockVerifier is a utility tool to verify that a building block is compliant.

The block includes a mashup where a Thingworx project xml file can be uploaded and will check if the project is a compliant building block and displays all findings. 

The block verifies for:

• If the XML is importable

• Identify missing core block entities Management_TS, Management_TT, Manager, EntryPoint_TT, EntryPoint

• Identify incorrect names for properties (should start with lower case)

• Identify incorrect names for services (should start with upper case)

• Identify incorrect inheritance on the block entities

• Identify incorrect suffix in entity names based on their type

• Project name in the names of all entities that are part of the building block

# Author
Adrian Voinia (Romania CoE) -  avoinia@ptc.com

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
Licensed under the MIT License (see LICENSE). Copyright © 2026 InnovatePro Management USA LLC d/b/a Velotic.
<!-- VELOTIC-LEGAL-END -->
