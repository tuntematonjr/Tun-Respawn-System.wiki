* Force respawns for side.
  * 0: Side (west, east, resistance, civilian) SIDE
  * 1: Reset Timer BOOL
  * `[west, false] call Tun_Respawn_fnc_force_Respawn`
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
* Kill switch for respawns. `tun_respawn_endRespawns` default `false`. Change it globaly to `true` and after that everyone go straight to specating after killed. Even if there is still tickets left.
* If using player tickest, you can modify players ticket count using `[player, 10] call Tun_Respawn_fnc_updatePlayerTicketCount` Where first param is player and second is new ticket count. 

