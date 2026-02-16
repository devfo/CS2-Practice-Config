# CS2-Practice-Config
>[!NOTE]
>Create a .txt File in the following direction,  
>C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\game\csgo\cfg\practicecfg.cfg
>
>Input the Code below, save the file to the name 'practicecfg' and rename it from .txt to .cfg.
>when launching an offline practice match in CS2, open the console and insert: exec practicecfg.cfg

## Code
```
sv_cheats                   1       // Enables cheat commands
mp_limitteams               0       // No player limit in teams
mp_autoteambalance          0       // No player balancing
mp_roundtime                60      // 60 minute round-timer
mp_roundtime_defuse         60      // 60 minute round-timer for de_ maps
mp_maxmoney                 60000   // Money, max allowed 
mp_startmoney               60000   // Money, starting amount 
mp_freezetime               0       // Disables freezetime
mp_buytime                  9999    // Buy anytime 
mp_buy_anywhere             1       // Buy anywhere
sv_infinite_ammo            1       // Ammo: infinite
ammo_grenade_limit_total    5       // Ammo: Allows you to hold all types of grenades
sv_grenade_trajectory       1       // Grenade trajectory visible
sv_grenade_trajectory_time  10      // Grenade trajectory time visible
sv_showimpacts              1       // Bullet impacts visible
sv_showimpacts_time         10      // Bullet impacts time visible
mp_respawn_on_death_ct 1
mp_respawn_on_death_t 1

bot_kick
god
mp_warmup_end
mp_restartgame 1
```
