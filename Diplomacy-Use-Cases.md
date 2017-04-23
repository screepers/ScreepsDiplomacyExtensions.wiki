# Being a Good Neighbor

* Upon request open a rampart
  * the "hello world" of any diplomacy module
  * will have code in common with communicating path/fatigue information
* Creeps carrying MELEE parts should communicate their pathfinding information when FIND_HOSTILE_CREEPS are within 3 squares (or any present in room?)
  * if fatigue===0 then estimate cost of current step and communicate tick delay to next step
  * for non-combat purposes this can be unencrypted, in combat situations the number of participants influences whether or not this should be encrypted
* Creeps entering another player's territory may communicate the coordinate they wish to exit thru
  * players coordinating could request adjustments to account for each other's traffic patterns?
* players may initiate the handoff of a room (possibly after offline communication, so this feature should be manually primed)
  * when coordinating a room handoff the reservation timing should be communicated

# Combat

* creeps in coordinated combat should communicate their movement plans
* creeps in coordinated combat should communicate their targeting and timing plans
  * coordinated spread or focus fire is critical for successful joint operations
* creeps in coordinated combat must communicate to allies when they AOE
  * makes target estimation simpler in a coordinated attack
  * must NOT utilize ECB encryption mode to prevent information disclosure
  * must utilize a generic "encrypted" verb or "encrypted" signifier bit
* encryption must use block padding to defeat traffic analysis, in other words every encrypted say must be maximum length
