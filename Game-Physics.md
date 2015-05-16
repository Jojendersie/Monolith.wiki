## Component Destruction
A component has an energy level at which it gets evaporated and is destroyed. The standard component energy is at 50K (degree Kelvin). The evaporation energy is computed as sum of heat capacity, enthalpy of fusion and enthalpy of vaporization until vaporization temperature of the material/component.

Since energy can be added over time (weak weapons...) each voxel stores its energy till destruction measured in an arbitrary scale (hit points) from 0 to 2^16-1. I.e. it is maximal if no damage was made and goes towards 0 till evaporation. The maximal specific value of hit points is computed form the evaporation energy where 1 hit point is approximating 500kJ.

Consequences: The smallest weapon in the game must have 500 kJ damage per shot and each other must have a multiple of this quantity.