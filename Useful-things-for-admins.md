* Force respawns for side.
  * 0: Side ("west", "east", "guer", "civ") <STRING>
  * 1: Reset Timer  <BOOL>
  * `["west", false] call Tun_Respawn_fnc_force_Respawn`
  * Run on server
* Remaining tickets for side, can be modified at server
  * Tun_Respawn_tickets_west
  * Tun_Respawn_tickets_east
  * Tun_Respawn_tickets_guer
  * Tun_Respawn_tickets_civ
* Time when next wave comes. Time is checked from cba_missiontime. 
  * Tun_Respawn_wait_time_west
  * Tun_Respawn_wait_time_east
  * Tun_Respawn_wait_time_guer
  * Tun_Respawn_wait_time_civ