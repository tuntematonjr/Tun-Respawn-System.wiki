* In editor. 
Atributes -> Multiplayer -> Respawn = Respawn on Custom Position
and uncheck all options 
![]( https://i.gyazo.com/2e3c5af2594bd70c10ce80ef4a6c1cea.png)

* In description.ext 

`respawn = "Base"; `

`Respawndelay = 999; `

`DisabledAi = 1; `

* In init.sqf 
`[] call compile preprocessFileLineNumbers "respawnInit.sqf"; `

* Unit must have defined following variables.

-Tun_Respawn_Role //param/role which define what gear to give unit.

-Tun_Respawn_gearPath //Path to gearscript file what will be run on respawn.

*In missin you need following modules

- Tun_Respawn_Module_waitingarea
- Tun_Respawn_Module_Respawn_point