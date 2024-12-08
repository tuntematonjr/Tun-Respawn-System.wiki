* Remaining tickets for side
  * 0: Side (west, east, resistance, civilian) SIDE
  * `[west] call tunres_Respawn_fnc_getSideTicketCount`
* Time when next wave comes. Time is checked from cba_missiontime. 
  * 0: Side (west, east, resistance, civilian) SIDE
  * `[west] call tunres_Respawn_fnc_getRemainingTime  `

Admin can use the following chat commands:
- `#force_respawn`: Requires a side variable (west,east,resistance,civilian).
Example: `#force_respawn resistance` — This will force a respawn wave for the resistance side.
- `#set_tickets`: Requires a side (west,east,resistance,civilian) and a count (number) separated by a comma.
Example: `#set_tickets east,66` — This sets the ticket count for the specified side. Works only for side tickets.
