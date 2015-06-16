To build and change components use the ComponentEditor found in Monolith\Tools.

Excerpt from the voxel.json:

    {
      "PerVoxelInfo": [
        {
          "Name": "Water",
          "Solid": true,
          "Mass": 1.0,
          "Threshold Energy": 334000.0,
          "Reaction Energy": 0.0,
          "Hydrogen": 10,
          "Carbon": 0,
          "Metals": 0,
          "Rare Earth Elements": 0,
          "Semiconductors": 0,
          "Heisenbergium": 0,
          "Materials": [0, 0x86DCCB29],
          "TextureResolution": 2,
          "Texture": [0 , 0, 0 , 1, 1, 0, 0, 0],
          "Border Texture": [0 , 0, 0 , 1, 1, 0, 0, 0]
        },
        {
          "Name": "Stone"
        }
      ]
    }

The file consists of an array of component/voxel descriptions. Each component should define all properties from the given excerpt. Later in the project there will be meaningful warnings and defaults. Currently it would just crash.
The properties:
* **Name**: The name of the component in game
* **Solid**: Boolean value required for rendering: a component is solid if its volume texture does not have holes. The solid property makes things faster.
* **Mass**: Mass in _[kg]_ per voxel
* **Threshold Energy**: Energy in _[kJ]_ required to evaporate this material (used for destruction)
* **Reaction Energy**: What happens on destruction. Positive values mean exothermic reaction. _[kJ]_
* **Hydrogen**: Amount of Hydrogen resource
* **Carbon**: Amount of Carbon resource
* **Metals**: Amount of Metals resource
* **Rare Earth Elements**: Amount of Rare Metal resource
* **Semiconductors**: Amount of Semiconductor resource
* **Heisenbergium**: Amount of Heisenbergium resource - the special element in this game (it is somewhat unsharp)
* **Colors**: A lookup table for the following volume textures
* **TextureResolution**: Side length of the volume textures. Eg. 2 means 2x2x2 = 8 voxels. Target default resolution is 16. Any smaller versions will be generated automatically.
* **Texture**: Stand alone texture for a component. Define `TextureResolution`^3 values in [0,n] where n is the size of the `Colors` table.
* **Border Texture**: Texture with the same definition as `Texture`. This one is used to create a transition between components if it has a neighbor.
* **Component Type": ["Drive", "Weapon", "Shield", "Storage", "Computer", "Static", "Sensor"]
* **additional information**: Certain components have more than the properties described above depending on there function.
    * **Energy Output** _[kJ/s]_ Maximum energy output of the component. Reactors can always provide that energy.
    * **Energy Drain** _[kJ/s]_ Maximum energy usage of the component. This information is valid for: Weapons, Shields, Drives, Sensors and Lifesupport
    * **Damage** Damage per shot in _[kJ]_
    * **Cooldown** Time in _[s]_ between shots at maximum energy supply. If energy supply is smaller the cooldown gets longer.
    * **Range** Range of a weapon in _[<cosmic unit>]_ or range of a sensor. For sensors the range increases relatively if multiple components are working together.
    * **Projectile Speed** Speed of any kind of shots in _[<cosmic unit>/s]_
    * **Projectile Presentation** Type of particle system for rendering ("RedBeam", ...)
    * **Thrust** _[kN]_ at maximum energy supply.
    * **Shield Regeneration** _[hit points/s]_
    * **Shield Component Type** The component which is spawned and regenerate by the shield.
    * **Life Support** Number of supportable storage components _[#vox]_
    * **Capacity** Capacity of energy reservoir in _[kJ]_