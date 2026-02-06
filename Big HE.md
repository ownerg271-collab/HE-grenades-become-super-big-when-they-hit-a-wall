sv_cheats 1;
ent_create logic_eventlistener {"EventName" "grenade_bounce" "isEnabled" "1" "targetname" "game_3"};
sv_infinite_ammo 1;
sv_hegrenade_damage_multiplier 2;
ent_create point_servercommand;
ent_fire !player addoutput OnUser3>point_servercommand>command>grenkis>0>0;
alias grenkis "ent_fire game_3 addoutput OnEventFired>hegrenade_projectile>setscale>10>0>0";
ent_fire !player fireuser3:1;
