# Respawn system

### CBA settings
| Variable        | Explanation           | Default  |
| ------------- |:-------------:| -----:|
| `Tun_Respawn_enable      `| If true, enables respawn system | `false`|
| `Tun_Respawn_killJIP       `| If true, kill all jip players after set time      |   `true` |
| `Tun_Respawn_killJIP_time  `| Time after all JIPs are killed (Minutes)      |    `20` |
| `Tun_Respawn_respawn_type  `| Wave respawn types `"default"`: Infinite waves. `"Sidetickets"`: Waves until side runs out of tickets     |    `default` |
| `Tun_Respawn_use_gearscript  `| Use or not to use gearscript. Thats the real question      |    true |
| `Tun_Respawn_time_west  `| Time between waves (minutes)      |    `15` |
| `Tun_Respawn_time_east  `| Time between waves (minutes)      |    `15` |
| `Tun_Respawn_time_guer  `| Time between waves (minutes)      |    `15` |
| `Tun_Respawn_time_civ  `| Time between waves (minutes)      |    `15` |
| `Tun_Respawn_spectate_Cameramode_1st  `| Enables 1st person camera for spectator |    `true` |
| `Tun_Respawn_spectate_Cameramode_3th  `| Enables 3th person camera for spectator | `true` |
| `Tun_Respawn_spectate_Cameramode_free  `| Enables free movement camera for spectator | `true` |
| `Tun_Respawn_tickets_west`  | Side ticket count | `0` |
| `Tun_Respawn_tickets_east`| Side ticket count | `0` |
| `Tun_Respawn_tickets_guer`| Side ticket count | `0` |
| `Tun_Respawn_tickets_civ`| Side ticket count | `0` |

### Variables
| Variable        | Explanation           | Default  |
| ------------- |:-------------:| -----:|
| `Tun_Respawn_wait_time_west`| Time when next wave comes. Time is checked from cba_missiontime. `(GVAR(wait_time_west) - cba_missiontime)` | `0` |
| `Tun_Respawn_wait_time_east`| Time when next wave comes. Time is checked from cba_missiontime. `(GVAR(wait_time_east) - cba_missiontime)` | `0` |
| `Tun_Respawn_wait_time_guer`| Time when next wave comes. Time is checked from cba_missiontime. `(GVAR(wait_time_guer) - cba_missiontime)` | `0` |
| `Tun_Respawn_wait_time_civ`| Time when next wave comes. Time is checked from cba_missiontime. `(GVAR(wait_time_civ) - cba_missiontime)` | `0` |
| `Tun_Respawn_disconnected_players`| Player UID who have disconnected. Usesd to save tickets when rejoin | `[]` |
| `Tun_Respawn_respawnpos_west`| Used to store respawn point data from module. Side specifig markername, logic wich is used to define side and position and original position `["markername", LOGIC, original pos]`| `nil` |
| `Tun_Respawn_respawnpos_east`| Used to store respawn point data from module. Side specifig markername, logic wich is used to define side and position and original position `["markername", LOGIC, original pos]`| `nil` |
| `Tun_Respawn_respawnpos_guer`| Used to store respawn point data from module. Side specifig markername, logic wich is used to define side and position and original position `["markername", LOGIC, original pos]`| `nil` |
| `Tun_Respawn_respawnpos_civ`| Used to store respawn point data from module. Side specifig markername, logic wich is used to define side and position and original position `["markername", LOGIC, original pos]`| `nil` |
| `Tun_Respawn_enabled_west`| True if respawn system is initiatet for side | `false`|
| `Tun_Respawn_enabled_east`| True if respawn system is initiatet for side | `false`||
| `Tun_Respawn_enabled_guer`| True if respawn system is initiatet for side | `false`|
| `Tun_Respawn_enabled_civ`| True if respawn system is initiatet for side | `false`|
| `Tun_Respawn_flag_west_spawn`| (only for server) Flagpole at respawn point | `null`|
| `Tun_Respawn_flag_east_spawn`| (only for server) Flagpole at respawn point | `null`|
| `Tun_Respawn_flag_guerrila_spawn`| (only for server) Flagpole at respawn point | `null`|
| `Tun_Respawn_flag_civilian_spawn`| (only for server) Flagpole at respawn point | `null` |
| `Tun_Respawn_waitingarea_west`| Used to store waiting area data from module. Side specifig markername, logic wich is used to define side and position and original position `["markername", LOGIC, original pos]`| `nil` |
| `Tun_Respawn_waitingarea_east`| Used to store waiting area data from module. Side specifig markername, logic wich is used to define side and position and original position `["markername", LOGIC, original pos]`| `nil` |
| `Tun_Respawn_waitingarea_guer`| Used to store waiting area data from module. Side specifig markername, logic wich is used to define side and position and original position `["markername", LOGIC, original pos]`| `nil` |
| `Tun_Respawn_waitingarea_civ`| Used to store waiting area data from module. Side specifig markername, logic wich is used to define side and position and original position `["markername", LOGIC, original pos]`| `nil` |
| `Tun_Respawn_flag_west`| (only for server) Flagpole at waiting area | `null`|
| `Tun_Respawn_flag_east`| (only for server) Flagpole at waiting area | `null`|
| `Tun_Respawn_flag_guerrila`| (only for server) Flagpole at waiting area | `null`|
| `Tun_Respawn_flag_civilian`| (only for server) Flagpole at waiting area | `null` |
| `Tun_Respawn_savedgear`| (local) save player all gear | `[_uniform, _vest, _headGear, _backPack, _googles, _primaryWeapon, _secondaryWeapon, _handGunWeapon, _uniformItems, _vestItems, _backPackItems, _primaryWeaponItems, _secondaryWeaponItems, _handGunItems, _assignedItems]`|


### Unit/OBJ Variables
| Variable        | Explanation           | Default  |
| ------------- |:-------------:| -----:|
| `Tun_Respawn_waiting_respawn`| Value (bool) if player is waiting respawn | `false` |

# MSP

### CBA settings
| Variable        | Explanation           | Default  |
| ------------- |:-------------:| -----:|
| `Tun_MSP_enable`| If true, enables mobile spawn point system | `false`|
| `Tun_MSP_report_enemies`| If true, enables reporting enemies near msp | `true` |
| `Tun_MSP_report_enemies_interval`| Time between checking if there is enemies near (seconds) | `30` |
| `Tun_MSP_report_enemies_range`| Range for reporting enemies | `500` |
| `Tun_MSP_contested_radius_max`| Range for checking if there is more enemies than friendlies | `500` |
| `Tun_MSP_contested_radius_min`| Range for checking if there is even one enemy | `200` |
| `Tun_MSP_contested_check_interval`| Time between checking if there is enemies and update contested status | `30` |
| `Tun_MSP_progresbar_time_setup`| Time it takes to setup MSP  | `5` |
| `Tun_MSP_progresbar_time_pack`| Time it takes to pack MSP | `5` |
| `Tun_MSP_clasnames_east`| Classname for msp vehicle | `O_Truck_03_transport_F` |
| `Tun_MSP_clasnames_west`| Classname for msp vehicle | `B_Truck_01_transport_F` |
| `Tun_MSP_clasnames_resistance`| Classname for msp vehicle | `I_Truck_02_transport_F` |
| `Tun_MSP_clasnames_civilian`| Classname for msp vehicle | `C_Truck_02_transport_F` |
| `Tun_MSP_`|  | ` ` |

### Variables
| Variable        | Explanation           | Default  |
| ------------- |:-------------:| -----:|
| `Tun_MSP_contested_east`| If true, MSP is contested/disabled | `false` |
| `Tun_MSP_contested_west`| If true, MSP is contested/disabled | `false` |
| `Tun_MSP_contested_guer`| If true, MSP is contested/disabled | `false` |
| `Tun_MSP_contested_civ`| If true, MSP is contested/disabled | `false` |
| `Tun_MSP_status_east`| If true, MSP is builded | `false` |
| `Tun_MSP_status_west`| If true, MSP is builded | `false` |
| `Tun_MSP_status_guer`| If true, MSP is builded | `false` |
| `Tun_MSP_status_civ`| If true, MSP is builded | `false` |
| `Tun_MSP_vehicle_east`| Active MSP vehicle, objnull if no active msp | `objnull` |
| `Tun_MSP_vehicle_west`| Active MSP vehicle, objnull if no active msp | `objnull` |
| `Tun_MSP_vehicle_guer`| Active MSP vehicle, objnull if no active msp | `objnull` |
| `Tun_MSP_vehicle_civ`| Active MSP vehicle, objnull if no active msp | `objnull` |
| `Tun_MSP_enemies_near`| True if there is enemies near MSP | `false` |



### Unit/OBJ Variables
| Variable        | Explanation           | Default  |
| ------------- |:-------------:| -----:|
| `Tun_MSP_side`| Side defined for all MSP vehicles type | `side` |
| `Tun_MSP_objects`| MSP prop objects | `[]` |