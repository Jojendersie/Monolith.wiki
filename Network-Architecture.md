Soon we will plan/describe our network architecture here.

Its going to be something creative:
- Hiding network entirely in Jobs?
- Assuming honest players - as long as the code is deterministic there is no need for a sync

# External Links / Readings

- http://www.gamasutra.com/view/feature/3094/1500_archers_on_a_288_network_.php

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