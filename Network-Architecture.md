Soon we will plan/describe our network architecture here.

Its going to be something creative:
- Hiding network entirely in Jobs?
- Assuming honest players - as long as the code is deterministic there is no need for a sync

# External Links / Readings

- http://www.gamasutra.com/view/feature/3094/1500_archers_on_a_288_network_.php
- http://www.gamasutra.com/view/feature/3230/dead_reckoning_latency_hiding_for_.php

# Requirements (Brainstorming)

- ~1000 entities, number scales primary with the number of solar systems
- Games with less players can be played on smaller maps -> number scales with number of players
- Hide away: other algos should not get more complicated because of network
- A player must only have information about everything he/his entities see
- Fog of war: A player who has seen something must not necessarily have the newest info
- Most large objects were created generic -> only incremental patches required (if number of changes too large it could be better to sync the remaining object)
- Physic simulation should do as few as possible redundant work
- Fixed step size physic - should be the same on all systems
- Sparsity of space should be an advantage
- LAN only?

# Usecases

- A user gives Input: Quick and guaranteed
- A weapon fires: one has ground truth
- Something active is destroyed (a weapon): visible simulation != damage (only one can handle damage)
- Something is created: AI decision
- Entities appear/destroy
- Movement simulation: local simulation + sync
- Collision detection/resolve: heavy task + sync
- Pause
- Chat

# Mechanics

- Create/Destroy entity
- Modify a model (add/remove components)
- Commandos: New target for AI
- Chatmessages
- Physical state updates
- Gamemaking: Player dead, Pause, Connection loss, Game Over
- Gamestart: sync time, create universe
- Object Properties: store, AI meta information

# Architecture
- Rendering is parallel: mutex locks when transformation updates
- Dedicated server: server/client jobs
- Fixed timestep: N fps movement (server and client)
  - server sends syncs
  - every M steps everybody send I am ready -> global slow down if necessary
- Collision detection: Server only (parallel), sends updates
- Player Commands: Use server round-trip time to estimate a time step where to start the execution
  - the server is the ground truth -> if it starts in time the player will see no influence
    if it fails it will reset the player
- Threads: Render, Movement (+Input + Poll syncs), Update(receives network update changes)
- Sync:
  - UDP syncs for small amounts of objects (round trip through all objects)
  - some messages are handled in parallel (poll and decide)
- Messages:
  - Broadcast, To server
  - No guarantee ("UDP"), must reach target, must reach in correct order ("TCP")
  - Class hierarchy for serialization/deserialization