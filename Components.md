A voxel is a volumetric pixel - it is not more than a technical construct. A component in Monolith is a functional entity which resides in a voxel. This page will be filled with the designs of different components

# Basic Principles
Every component is constructed from 6 basic resources which redrop if the component is destroyed. The universe of Monolith will be at least material preserving. The resources are Water, Minerals, Metals, Rare Metals, Alloys and Polymers.
Most of the components will consume energy to work. Energy balancing is a key element in micro-gaming of single ships. A weapon and an engine will consume the energy from a reactor. If there is not enough energy for both of them one must decide.
Energy will be created out of the void from reactor components. Otherwise the gameplay would become to complicated to be funny. So energy will not be preserved.

# Types
## Reactors
- always create energy

### ... TODO enumerate

## Energy Reservoirs
- capacity
- maximum load and output energy flow
- grouped by computer systems
- energy is managed per group (if one is destroyed an the rest has enough capacity no energy is lost)

## Storages
- can contain components and resources
- capacity 1x life form = 5x component = 50x resources
- capacity may be larger than one component
- not controlled by computers
- local clustering increases efficiency
  - e.g. 15x resources, 1x component then 2x storage -> 30x res and 2xcomponents
  - X% bonus for each shared side with another storage
- may contain living beings (live support)
  - compressing humans may lead to uncomfortable feelings ^^
- stuff stored inside is distributed randomly among the available storage components  

## Live support
- enables live support for neighboured storage
- maximum number of storage voxels fixed

## Cockpit
- defines the camera points
- multiple cockpits allow switches

## Engines

## Hulls
- simply voxels that absorb much energy before getting destroyed

## Shields
- Spawns shield voxels (takes a lot of energy)
- Needs continuous energy to preserve spawned voxel
- Shield-Voxels have different durability (until destruction) and shields to regenerate with different speed
- There is at most one shield voxel layer (26 neighborhood must contain a real voxel)

## Sensors
- Each sensor has a range dependent on the energy input
- The maximum energy is clamped
- Efficiency is increased with the number: distMult ~ sqrt(n)

## Explosives

## Weapons
- Can have different cool downs and fire timings
- Whenever firing a single ray cast is done
  - if this would hit the own ship the weapon does not fire
  - otherwise it is considered as non-self hit, even if rotations later on may lead to incorrect animations
- Target is given from parent computer

## Miners

## Assemblers
- can build any component when the right blueprint and materials are provided

## Computer
Version I:
- components are attached to computer
- there is one central computer which defines the controlling player
- a computer has one energy-output-bar which is distributed to all attached units controllable
- if increasing energy all others are reduced automatically
- treeview / listview for all computers
- contain a script

// Version II:
// - there is a fixed energy distribution scheme (weapon, shield) / small maximum number of computers
// - the energy level is controlled with a circle menu

# Creating and Changing Types
The appearance and properties of components are defined by a json file. On [this page](https://github.com/Jojendersie/Monolith/wiki/Component-Format-Description) you will find a description of the file content.

# Design
- The target resolution is 16x16. Dynamic resolution handling is theoretically possible but not implemented